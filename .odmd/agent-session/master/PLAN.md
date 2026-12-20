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

## Run 4 verification (2026-12-20T03:03Z) — DONE
- `git log`: HEAD = `08e57a9` (run 3 fix restoring `eventBus.eventBusName` for
  `eventBusSrc` and `eventBusSrc.source`); working tree only has build artifacts
  (`.scripts/build.sh` mode, `package-lock.json`, untracked `.npmrc`), no code changes.
- `aws cloudformation describe-stacks coffee-shop-foundation--master` (us-west-1):
  UPDATE_COMPLETE at 2026-12-20T03:03:48Z, `buildSrcRev=08e57a96c482df...`,
  `odmdDepRev={@ondemandenv/odmd-contracts-sandbox:0.1.16}`.
- Deployed template (`get-template --template-stage Original`) for
  `odmdshareoutbmastersharevalues1DF54900` has `bus-src` and `bus-src/ev-src` =
  `{"Ref": "coffeeshopeventbusDFC30CE6"}`.
- Stack resource `coffeeshopeventbusDFC30CE6` is CREATE_COMPLETE with physical name
  `coffeeshopfoundationmastercoffeeshopeventbus9830A5F7`; the earlier 03:00 update
  successfully ran the share custom resource (UPDATE_COMPLETE 03:01:03Z) against this
  corrected template.
- Direct `ssm:GetParameter /odmd-share/...` is denied to this read-only role, but the
  deployed template + successful custom-resource update are sufficient evidence the
  share now points to the real, existing bus.
- Consumer `coffeeShopOrderManager@b..master` will be re-woken by the restored share
  value; no further producer request needed.

## Run 5 verification (2026-12-20T03:23Z) — DONE, session closed
- Wake: branch moved `b0a148d` (run 4's PLAN.md commit) -> `3205a55`, a human commit
  ("chore: restore generated workflow agent step to always() after request-channel
  test") touching only
  `.github/workflows/ODMD_coffee-shop-foundation-CdkGithubWFus-west-1-workspace1.yaml`
  (restores `if: always()`, replaces the request-channel test `if:`). Not our code and
  CI workflows are not editable by this agent.
- Stack code unchanged since run 3's fix: `git diff 08e57a9..HEAD -- lib/coffee-shop--foundation-stack.ts package.json`
  is empty; `lib/coffee-shop--foundation-stack.ts` lines 73-74 still map
  `eventBusSrc` and `eventBusSrc.source` to `eventBus.eventBusName`.
- AWS `coffee-shop-foundation--master` (us-west-1): UPDATE_COMPLETE at
  2026-12-20T03:20:13Z, `buildSrcRev=3205a55d24ac6ab3f1a793360bb23e5e064a02aa`,
  `odmdDepRev={@ondemandenv/odmd-contracts-sandbox:0.1.16}`. Deployed template
  `odmdshareoutbmastersharevalues1DF54900` still has `bus-src` and `bus-src/ev-src` =
  `{"Ref": "coffeeshopeventbusDFC30CE6"}`, and that EventBus is CREATE_COMPLETE
  physically `coffeeshopfoundationmastercoffeeshopeventbus9830A5F7`.
- No change needed. Session intent met; this wake was an external (human) commit
  after a `done` handoff, so `ODMD-SESSION: close` applies.

## Next run
- Nothing. Session closed; reopen only if a new share/contract wake requires it.
