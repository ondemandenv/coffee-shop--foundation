# Session 1-source — coffee-shop-foundation

## Goal
Keep `coffee-shop-foundation` (build `coffee-shop-foundation`, enver `b..master`,
`Custom::CdkGithubWF`, workspace1 / us-west-1) in line with its contractsLib contract
and its docs-in-code.

## What woke this run (run 2)
- Own branch moved `9611f67` (previous agent SYNCED commit) -> `a18138e`
  (`chore(deps): contracts-sandbox 0.1.16 + base 0.1.19; align aws-cdk-lib 2.273`).
- Diff: `package.json`/`package-lock.json` bump `@ondemandenv/odmd-contracts-sandbox`
  `^0.0.63` -> `0.1.16` (now depends on `@ondemandenv.dev/contracts-lib-base` `0.1.19`),
  `aws-cdk-lib` `2.173.2` -> `2.273.0`, `aws-cdk` `2.173.2` -> `2.1144.0`;
  source imports switched from `@ondemandenv/contracts-lib-base` to
  `@ondemandenv.dev/contracts-lib-base` in `bin/coffee-shop--foundation.ts` and
  `lib/coffee-shop--foundation-stack.ts`.
- Job status before this step: success.

## Established (evidence)
- No remaining imports of old `@ondemandenv/contracts-lib-base` in source (`grep` across
  ts/js/json excluding node_modules/cdk.out); only sandbox package + new `.dev` scope.
- Deployed state: `aws cloudformation describe-stacks --region us-west-1
  --stack-name coffee-shop-foundation--master` -> `UPDATE_COMPLETE`,
  LastUpdatedTime `2026-12-20T02:15:13Z`, `odmdDepRev` = `{@ondemandenv/odmd-contracts-sandbox:0.1.16}`.
  So the upgraded dependency is already what the live stack runs.
- Contract (`node_modules/@ondemandenv/odmd-contracts-sandbox/dist/lib/repos/coffee-shop/
  coffee-shop-foundation-cdk.js` + `docs/SERVICE_OVERVIEW.md`): publishes
  `eventBusSrc` (EvBusSrcRefProducer, child `ev-src` -> `.source`),
  `configTableName`, `countTableName`; `agentOptIn.enabled = true`,
  runner `odmd-sbx-tp-14`, maxSteps 120, maxCostUsd 3 (workflow already has that runner
  and agent step).
- Stack (`lib/coffee-shop--foundation-stack.ts`) creates EventBus + log rule, config table
  seeded from menu.json + config row, counting table seeded with orderID=0, and exports
  all four cross-refs via `OdmdShareOut`: configTableName, countTableName, eventBusSrc,
  eventBusSrc.source. Matches contract/docs; no gap.
- Synth output in `cdk.out/coffee-shop-foundation--master.template.json` includes
  `odmdDepRev` parameter and the expected custom resources.

## Not touched
- Dirty files `.scripts/build.sh`, `lib/initDynamo/package-lock.json`, `.npmrc`, and
  `package-lock.json` (npm normalization adding `dev: true` flags) are build/platform
  artifacts from the job, not edited by this agent.

## Next run
- Nothing pending. Session proposed for close: dependency upgrade verified against
  deployed stack and contract, no source change needed.
