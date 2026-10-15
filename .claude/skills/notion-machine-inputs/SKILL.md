---
name: notion-machine-inputs
description: Turn a Makina "New Machine checklist" in Notion (its Machines table and Shared parameters table) into the input JSON files under script/deploy/inputs that this repo's EncodePeripheryInitData, ScheduleCreateMachine and CreateMachine scripts read, then drive those scripts per machine and write the results back to Notion. Use this whenever someone asks to prepare, export, generate, refresh or check machine deployment inputs from Notion, to deploy the machines on a "<Operator> <Machine(s)> Checklist" page, or mentions the Machines / Shared parameters tables, the Inputs confirmed or Confirmed ticks, <Hub>-<Name>.json files, or "the checklist page".
---

# Notion checklist to machine inputs

Each launch has a checklist page in Notion. It is duplicated from the
[New Machine checklist (template)](https://app.notion.com/p/3aaed517186a813592cac3511778f6be) and named
`<Operator> <Machine(s)> Checklist`. The page is the sign-off record for the launch, and two inline tables on it hold
everything the zap needs:

- **Machines**: one row per machine, holding the values that differ between machines;
- **Shared parameters**: one row per JSON field common to every machine in the launch, keyed by the dotted path it lands in.

This skill turns those rows into the four input files the deployment scripts read, so nobody encodes anything by hand.

Commercial terms (fees, capacity, branding, accounting update frequency) are agreed first in the operator's copy of the
[Operator Intake Form](https://app.notion.com/p/3aded517186a8052b288d1edc7a8327a). Section 0 of the checklist links to it.
Rows filled from it are marked **Source = Intake form**.

## 1. Read the page and the tables

1. Ask for the checklist page if the user hasn't given it, then `notion-fetch` it. Each duplicated page has **its own**
   databases, so always take the two `collection://` ids from the page's `<database ... data-source-url>` tags. Never
   reuse the template's ids or another launch's.
2. Read both tables completely before writing anything. Use `notion-query-data-sources` in **rows** mode, which keeps
   addresses and long numbers intact.
3. From section 0, note the operator, the hub chain and the intake form link. Fetch the intake form and read the
   **accounting update frequency** the operator committed to (section 8, "Update frequency agreed with the operator").

Machines columns used: `Name` (title), `Hub chain` (Ethereum / Base / Other), `Accounting token (hub)`,
`Token decimals`, `Share token name`, `Share token symbol`, `Salt`, `Inputs confirmed`, `Stage`. The oracle columns
(`Oracle provider`, `Feed 1/2 address`, `Feed 1 decimals`, `Feed 1/2 staleness (s)`, `Oracle registered`) drive the
OracleRegistry batch (checklist section 4), not these files.

Shared parameters columns: `Key` (title, the JSON path), `Value` (encoded value; lists comma-separated), `Confirmed`,
`Group`, `Source`, `Human value`, `Reference value`, `Notes`.

## 2. Respect the gates

Export a machine only when its **Inputs confirmed** box is ticked and every exported Shared parameters row has
**Confirmed** ticked. These ticks are the review trail: the same input file is hashed at schedule time and at execute
time, so a value that slips in unreviewed ends up on-chain. If the user asks for a dry run or a preview, write the
files but say clearly which gates are not met. Never skip the check silently.

Refuse, and say why, when:

- a row a file needs is missing or empty (every key in the table below);
- the machines in one launch have different **Hub chain** values (one launch, one hub), or the hub is **Other**
  (check that the repo has a zap output for it first);
- a fee split doesn't sum to 10000, or its receivers list has a different length;
- a fee cap is off from its fee:
  - `machineInitParams.initialMaxFixedFeeAccrualRate` should be about 3 × `feeManager.mgmtFeeRatePerSecond`;
  - `initialMaxPerfFeeAccrualRate` should be about 3 × `perfFeeRate` / 31536000.

  Allow 0.01%: caps are often computed from the annual rate, e.g. SPCXc's 475646879 vs 3 × 158548959 = 475646877. The
  template's Notes give the formulas. A fee changed without recomputing its cap is the usual mistake;

- `machineInitParams.initialCaliberStaleThreshold` or `caliberInitParams.initialPositionStaleThreshold` is **not
  above** the accounting update frequency from the intake form. The Risk Manager sets both with margin over that
  commitment, otherwise the machine goes stale between normal updates;
- `redeemer.implemId` is 2002 (AsyncRedeemerFee) but the `redeemer.redeemFeeRate` / `redeemer.maxRedeemFeeRate`
  rows are missing;
- an address isn't 40 hex characters, or two machines share a salt or a share token symbol;
- the mechanic, an accounting agent, the Risk Manager and the Security Council are not all distinct addresses.

## 3. Write the four files per machine

**File name:** `<Hub>-<Name>.json`, where `<Name>` is the Machines row title and `<Hub>` follows the repo's network
prefix: **`Mainnet`** for Ethereum, **`Base`** for Base (e.g. `Base-AAPLc.json`, `Mainnet-USDC.json`). Use the same name
in all four folders so one set of env vars covers a machine.

| File                                                          | Contents                                                                    |
| ------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `script/deploy/inputs/create-machines/<Hub>-<Name>.json`      | Machine, caliber, governance params, token, salt (shape of `TEMPLATE.json`) |
| `script/deploy/inputs/machine-depositors/<Hub>-<Name>.json`   | `depositor.*` rows                                                          |
| `script/deploy/inputs/machine-redeemers/<Hub>-<Name>.json`    | `redeemer.*` rows                                                           |
| `script/deploy/inputs/machine-fee-managers/<Hub>-<Name>.json` | `feeManager.*` rows                                                         |

Mapping rules, and the reasons behind them:

- **`Key` is the JSON path.**
  - `machineInitParams.*`, `caliberInitParams.*`, `makinaGovernableInitParams.*` and
    `spokeSnapshotConsumerInitParams.initialCreWorkflowIds` go to the same path in the create-machines file.
  - `depositor.x`, `redeemer.x` and `feeManager.x` go to the top-level `x` of their module file (including `implemId`).
  - `zap.executor` and `zap.delay` become the top-level `executor` and `delay`.
  - `setupAMFunctionRoles` and `bridgeAdapterInitParams` are top-level as named.
  - Rows whose key starts with `ref.` are reference values for reviewers and are never exported.
- **From the Machines row:** `accountingToken` (column "Accounting token (hub)"), `shareTokenName`, `shareTokenSymbol`,
  `salt`.
- **Fixed by the zap flow:**
  - `machineInitParams.initialDepositor`, `initialRedeemer` and `initialFeeManager` are the zero address, because the
    zap injects the modules it creates.
  - `peripheryParams` is the placeholder from `TEMPLATE.json` (implem ids 0, init data `0x`); the encoder overwrites it
    in step 4.
  - Never type encoded init data by hand.
- **Implementation ids** (the only ones `script/deploy/utils/PeripheryInitEncoder.sol` accepts):
  - depositor 1001 (DirectDepositor);
  - redeemer 2001 (AsyncRedeemer) or 2002 (AsyncRedeemerFee);
  - fee manager 3001 (WatermarkFeeManager).

  Anything else reverts in the encoder, so refuse it up front.

- **Redeemer fee fields:** write `redeemFeeRate` and `maxRedeemFeeRate` only for implem 2002. For 2001, leave them out
  (as in `machine-redeemers/Mainnet-Test.json`).
- **Numbers:** write as JSON numbers when they fit in 53 bits, otherwise as decimal strings (`initialShareLimit`,
  `perfFeeRate`, `minRedeemAmount`, max-uint values). `vm.parseJsonUint` accepts both; strings avoid precision loss in
  editors.
- **Booleans:** `true` / `false` text becomes JSON booleans. `depositor.sanctionsCheck` and `redeemer.sanctionsCheck`
  default to true in the template; write whatever the confirmed row says.
- **Lists:**
  - Comma-separated text, or a JSON array in the cell, becomes a JSON array.
  - An empty cell for a list key (`initialBaseTokens`, `initialAccountingAgents`, `initialCreWorkflowIds`,
    `bridgeAdapterInitParams`) becomes `[]`.
  - Don't add the accounting token to `initialBaseTokens`; the caliber adds it itself at initialisation.
- **Addresses:** copy as written (checksummed). `vm.parseJsonAddress` rejects a wrong-case checksum, so don't lowercase
  them.
- **Salt:** use the row's `Salt` if present. If it's empty:
  1. generate 32 random bytes (`openssl rand -hex 32`, prefix `0x`);
  2. write it into the file **and** into the row's Salt column with `notion-update-page`, so the record matches what
     will be scheduled.

  Salts must be unique per machine on the same chain.

Read one file back against `references/spcxc-example.md` to check the shape. Format only after the encode step, because
the encoder rewrites the machine file.

## 4. Encode, schedule, execute

The scripts pick their files from env vars. For machine `<Hub>-<Name>.json` (zap output `<Hub>-Prod.json`, already in
`script/deploy/outputs/hub-strategy-deployment-zaps/` for Mainnet and Base):

```bash
export ZAP_OUTPUT_FILENAME=<Hub>-Prod.json HUB_STRAT_INPUT_SUBDIR=create-machines \
  HUB_STRAT_INPUT_FILENAME=<Hub>-<Name>.json HUB_STRAT_OUTPUT_FILENAME=<Hub>-<Name>.json \
  DEPOSITOR_INPUT_FILENAME=<Hub>-<Name>.json REDEEMER_INPUT_FILENAME=<Hub>-<Name>.json \
  FEE_MANAGER_INPUT_FILENAME=<Hub>-<Name>.json

forge script script/deploy/EncodePeripheryInitData.s.sol                    # fills peripheryParams in the machine file
VIEW_MODE=true forge script script/deploy/ScheduleCreateMachine.s.sol       # target + calldata for the zap owner safe
VIEW_MODE=true forge script script/deploy/CreateMachine.s.sol               # target + calldata for the executor
```

**Order of operations:**

1. Write the files.
2. Run the encoder.
3. Run `yarn prettier:write`: the encoder's `vm.writeJson` output isn't prettier-clean, and CI lints `**/*.json`.
4. Commit the diff for review.
5. Schedule, then create.

The encoder only touches the `peripheryParams` block. It fills the ids and init data and reorders its keys
alphabetically; every other key keeps the value and order you wrote.

**Between scheduling and executing, the values in the machine file must not change.** Both scripts parse the file into
the same struct and hash the ABI-encoded payload, so a changed value means the executor's payload no longer matches the
scheduled one. Whitespace and key order aren't part of that hash, so formatting is harmless, but the simplest habit is
to leave the file alone once it's scheduled.

**View mode** (`VIEW_MODE=true`) needs no RPC or keys. It logs the target and calldata and writes no output file.

**Broadcasting:** drop `VIEW_MODE` and add `--rpc-url <network-alias> <wallet-options> --slow --broadcast` (the owner for
schedule, the executor for create).

- `foundry.toml` only declares `mainnet`. For a Base hub, add `base = "${BASE_RPC_URL}"` under `[rpc_endpoints]` and set
  `BASE_RPC_URL` in `.env`.
- `CreateMachine` writes `script/deploy/outputs/create-machines/<Hub>-<Name>.json` with the machine and hub caliber
  addresses.

**Migrating a pre-deposit vault** (checklist Appendix A3): use `HUB_STRAT_INPUT_SUBDIR=create-machines-from-pre-deposit`
with the `...FromPreDeposit` scripts. The file has `preDepositVault` in place of `accountingToken`, `shareTokenName` and
`shareTokenSymbol`. The tables have no column for the vault address, so ask for it and record it in the row's Notes.

## 5. Write results back

1. **Update the Machines row:** `Schedule tx`, `Create tx`, `Machine`, `Caliber` and `Stage` (Scheduled, then
   Deployed).
2. **Fill the module addresses:** `Depositor`, `Redeemer` and `Fee manager` from the machine's `depositor()`,
   `redeemer()` and `feeManager()` getters (`cast call`). Fill `Operator` from `operator()`, which is the mechanic
   unless Recovery Mode is on.
3. **Hand over the non-chain details** to whoever lists the machine in the app: Display name, Description, Logo SVG,
   Logo PNG 200x200 and the oracle feed.
4. **Hand over the accounting commitment** from the intake form to whoever runs the accounting agent, since checklist
   section 7 checks that it posts on that schedule.

## Worked example

`references/spcxc-example.md` holds the complete SPCXc case: the table values, the four resulting files, and the sha256
of the schedule calldata they produce. Reproducing that calldata is the regression check for this skill; do it whenever
the mapping rules or the repo scripts change. It was last re-run on `main` after the script cleanup (#11) on
2026-10-15 and still matches.
