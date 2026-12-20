# Session 1-source — coffee-shop-foundation

## Goal
Keep `coffee-shop-foundation` (build `coffee-shop-foundation`, enver `b..master`,
`Custom::CdkGithubWF`, workspace1 / us-west-1) in line with its contractsLib contract
and its docs-in-code.

## What woke this run
- Own branch moved `5ddc93a` -> `40c8b04` (`ODMD WORKFLOW`).
- The only diff is `.github/workflows/ODMD_coffee-shop-foundation-CdkGithubWFus-west-1-workspace1.yaml`:
  `runs-on: odmd-sbx-tp-14` and an appended `ondemandenv/wflact-aiAgentDev@ondemandenv`
  agent step (with `ODMD_ctRoRoleArn` / `ODMD_reqRoleArn`). Job status before this step: success.
- This is platform workflow plumbing, not service code.

## Established (evidence)
- Contract (`node_modules/@ondemandenv/odmd-contracts-sandbox/lib/repos/coffee-shop/coffee-shop-foundation-cdk.js`):
  `CoffeeShopFoundationEnver` (workspace1, us-west-1, b/master) publishes
  `eventBusSrc` (EvBusSrcRefProducer with child `ev-src` -> `.source`),
  `configTableName`, `countTableName` (both typed as `EvBusSrcRefProducer`, hence with child,
  though declared `OdmdCrossRefProducer`).
- Implementation (`lib/coffee-shop--foundation-stack.ts`) creates EventBus + log rule,
  DynamoDB config table seeded from menu.json + config row, DynamoDB counting table seeded
  with orderID=0, and exports all four cross-refs via `OdmdShareOut`:
  `configTableName -> configTable.tableName`, `countTableName -> countingTable.tableName`,
  `eventBusSrc -> eventBus.eventBusName`, `eventBusSrc.source -> eventBus.eventBusName`.
- `bin/coffee-shop--foundation.ts` targets `OndemandContractsSandbox.inst.getTargetEnver()`
  stack name. Code matches the typed contract; no gap observed.
- No `.odmd` docs-in-code directory exists in installed packages.
- Branch change is workflow yaml only; nothing in service source changed.

## Not touched
- Dirty files `.scripts/build.sh`, `lib/initDynamo/package-lock.json`, `.npmrc` are build/platform
  artifacts from the job, not edited by this agent.

## Next run
- Re-check trigger diff; if it is again workflow/platform-only and the build passed, change nothing.
- If a contracts/source change appears, verify typed producers vs `OdmdShareOut` map and synth.
