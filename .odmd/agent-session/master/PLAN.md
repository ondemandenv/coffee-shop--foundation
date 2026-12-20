# Session 2-source — coffee-shop-foundation

## Goal
Keep `coffee-shop-foundation` (build `coffee-shop-foundation`, enver `b..master`,
`Custom::CdkGithubWF`, workspace1 / us-west-1) in line with its contractsLib contract
and its docs-in-code.

## What woke this run (session 2-source, run 3)
- REAL external wake (not self-bounce): request from consumer
  `coffeeShopOrderManager@b..master`. Its deploy failed on
  `onWorkflowStartedrule7B16BADD`: "Event bus coffeeshopfoundationmissingbus does not
  exist"; trigger shows `/odmd-share/coffee-shop-foundation/b..master/bus-src` changed
  from `coffeeshopfoundationmastercoffeeshopeventbus9830A5F7` to
  `coffeeshopfoundationmissingbus`.
- Root cause: human test commit `b533c83` ("test(request-channel): publish a missing bus
  name to exercise the consumer->producer request") hardcoded `'coffeeshopfoundationmissingbus'`
  in `OdmdShareOut` for `myEnver.eventBusSrc` and `myEnver.eventBusSrc.source`
  (it also changed the workflow trigger `if:`, which we must not touch).

## Established (evidence)
- AWS `coffee-shop-foundation--master` stack is UPDATE_COMPLETE, deploy at
  2026-12-20T02:52:56Z, parameters `buildSrcRev=b533c83`,
  `odmdDepRev={@ondemandenv/odmd-contracts-sandbox:0.1.16}`.
- `aws cloudformation describe-stack-resources` (us-west-1) shows the EventBus still
  exists: logical `coffeeshopeventbusDFC30CE6`, physical
  `coffeeshopfoundationmastercoffeeshopeventbus9830A5F7`, status CREATE_COMPLETE.
  The two DynamoDB tables also exist. Only the shared bus-src values were wrong.
- Local `cdk.out/coffee-shop-foundation--master.template.json` lines 614-615 confirm
  both share outputs held `coffeeshopfoundationmissingbus`.

## Change this run
- Edited `lib/coffee-shop--foundation-stack.ts` to restore:
  - `[myEnver.eventBusSrc, eventBus.eventBusName]`
  - `[myEnver.eventBusSrc.source, eventBus.eventBusName]`
- Did NOT touch `.github/workflows` (rule 4 forbids editing CI workflows), nor the
  untracked `.npmrc`/build-artifact diffs.
- `npx tsc --noEmit` clean (see diff).
- This will be pushed to master and trigger a new deploy of the foundation stack,
  restoring share `bus-src` and `bus-src/ev-src` to the real bus name. The consumer's
  share change then re-wakes it to redeploy successfully.

## Next run
- Verify the deployed `coffee-shop-foundation--master` stack has `buildSrcRev` at this
  commit, and `/odmd-share/coffee-shop-foundation/b..master/bus-src` (and
  `bus-src/ev-src`) equals `coffeeshopfoundationmastercoffeeshopeventbus9830A5F7`.
- No further code change expected; emit `ODMD-VERDICT: SYNCED`, `ODMD-HANDOFF: done`,
  `ODMD-SESSION: keep` (close ignored on own-commit wake).
