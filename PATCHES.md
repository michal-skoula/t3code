# Fork patches

Changes this fork carries on top of upstream T3 Code. The nightly merge agent reads this file after
every merge and checks each entry against the built server, the way the entry says.

Fork changes branch from `main` and open their PRs against `main`, which is what gets built and
installed.

## preview_fill_credential

New preview tool that fills a saved login from the user's keychain service
(`bitwarden-agent-keychain`) into a
server browser tab. The agent never sees the password or code.

Files: `apps/server/src/preview/credentialFill.ts`, `apps/server/src/preview/KeychainClient.ts`, and
small hooks marked `Fork:` in `packages/contracts/src/previewAutomation.ts`,
`apps/server/src/mcp/toolkits/preview/{tools,handlers}.ts`, `apps/server/src/preview/ServerBrowser.ts`
and `ServerBrowserPage.ts` (`targetLocator` is exported). `agentContextBudget.json` carries the larger
tool list.

Configured by `T3_KEYCHAIN_URL` and `T3_KEYCHAIN_TOKEN_FILE` in the server's environment. The keychain
answers `POST /v1/credential {url, kind, itemId?}` and does the site check itself.

Still works if:

- `credentialFill.test.ts` and the ownership test in `ServerBrowser.test.ts` pass.
- On a built server, an agent can log into a local test page with a dummy login, and the password
  shows up in no preview tool output: snapshot, status, wait_for, evaluate.
- A fill on a page whose site doesn't match the saved login is refused, and nothing is typed.
- `preview_evaluate` is refused after a fill until a new page loads, and a fill is refused on a page
  where `preview_evaluate` already ran.
- Snapshots still show password fields as dots (upstream behavior this relies on).

## Server browser render scale and GPU

Two opt-in settings for the server's headless Chrome, read from the T3 server's environment
(`~/.t3/service.env` on workbench). Unset, behavior matches upstream: `--disable-gpu`, scale 2.

- `T3CODE_SERVER_BROWSER_SCALE=1` renders tabs at device pixel ratio 1 instead of 2 (1 to 3
  allowed). Software rendering pays for every pixel, so 1 draws a quarter of them.
- `T3CODE_SERVER_BROWSER_GPU=1` drops `--disable-gpu` and runs ANGLE on Vulkan, so a GPU passed
  into the VM gets used. Without a usable GPU, Chrome falls back to SwiftShader.

Files: `PreviewBrowserHost.ts` (`renderScale`, `renderingArgs`), and lines marked
`Fork:` in `ServerBrowserContexts.ts` (launch args, context `deviceScaleFactor`) and
`ServerBrowser.ts` (`RENDER_SCALE` now comes from the environment, which is also passed to the
contexts).

Still works if:

- The `renderingArgs` tests in `PreviewBrowserHost.test.ts` pass.
- On a built server with neither variable set, a server tab reports `devicePixelRatio` 2 and a
  SwiftShader WebGL renderer.
- With `T3CODE_SERVER_BROWSER_SCALE=1`, `devicePixelRatio` is 1, and snapshots and zoom still line up
  with clicks.

## Claude usage limits for setup-token instances

Claude Code reports no usage limits when signed in with a `claude setup-token` token, which lacks
the `user:profile` scope. For first-party setup-token instances the capabilities probe sends a
one-token Haiku request and reads the 5-hour and weekly windows from its response headers.

Files: `apps/server/src/provider/claudeSetupTokenUsage.ts`, a hook marked `Fork:` in
`apps/server/src/provider/Drivers/ClaudeDriver.ts`, and a sentence in `docs/user/providers-claude.md`.

Still works if:

- `claudeSetupTokenUsage.test.ts` passes.
- If upstream's Claude driver starts reporting limits for setup-token instances itself, say so and
  drop this patch instead of merging around it.

## Client viewport context

Each user message sent from web, desktop, mobile, or mobile-nitro stamps the sender's device type
(`phone`, `tablet`, or `desktop`) and CSS/point width onto `OrchestrationMessageContext.client`.
When the server projects a user message for a provider turn start or steer,
`projectUserMessageForProvider` appends a `<client_viewport>` line (and a narrow-screen formatting
hint under 768px). Slash commands, MCP tool messages, and scheduled tasks stay unchanged.

Files: `MessageClientViewport` in `packages/contracts/src/composerContext.ts`,
`projectUserMessageForProvider` in `packages/shared/src/composerContextReferences.ts`,
`ClientViewport` and `messageClientViewport` in `packages/client-runtime/src/platform/capabilities.ts`,
`startThreadTurn` and `editQueuedRun` in `packages/client-runtime/src/operations/commands.ts`,
`Fork:` hooks in `apps/{web,mobile,mobile-nitro}/src/connection/platform.ts`,
`apps/mobile-nitro/src/ui/chromePosture.ts` (`readIOSChromePosture`),
`apps/mobile-nitro/src/App.tsx`, `apps/server/src/orchestration-v2/restartSteerPrompt.ts`, and
`apps/server/src/orchestration-v2/ProviderTurnControlService.ts`.

Still works if:

- `composerContextReferences.test.ts` and `commands.test.ts` pass.
- Sending a message from a narrow browser window (< 768px) delivers `<client_viewport>` with the
  narrow-screen hint to the provider, while `/compact` goes through unchanged.

## Claude MCP elicitation choices

On Claude threads, an MCP elicitation form that spells out a one-time choice (an enum or `oneOf`
value such as `once` or `allow_once`) gets its buttons from the form, the way Codex threads already
do (`describeMcpElicitation`). `always` adds an "Always allow" button that sends `always` back in the
form content, and leaving it out hides the button. An approval server can then save Always itself
and refuse to offer it on risky requests. Upstream always shows Cancel / Decline / Always allow this
session / Approve, and both allow buttons send the same answer, so the server can't tell them apart.

Forms without a one-time choice (Computer Use and the like) keep upstream's fixed buttons and T3's
session grant. Picking a form's own `session` choice sends `session` and also records T3's grant.
Always records no grant, because the server keeps it. A prior session grant is not reused on a form
that hid session approval, and T3's own MCP approval requests keep upstream's non-persistent path.

Files: `claudeMcpElicitationOptions` and the `decision` parameter of
`claudeMcpElicitationAcceptance` in `apps/server/src/orchestration-v2/Adapters/ClaudeAdapter.ts`,
with `Fork:` hooks in its `onElicitationEffect`. `mcpElicitationOffersOneTimeChoice` and the
wider `describeMcpElicitation` input type are in `apps/server/src/provider/CodexMcpElicitation.ts`.

Still works if:

- The `MCP elicitation` tests in `ClaudeAdapter.test.ts` and `CodexMcpElicitation.test.ts` pass.
- On a built server, in a Claude thread, an MCP tool that elicits with
  `{decision: {type: "string", enum: ["once", "always"]}}` shows Cancel / Decline / Always allow /
  Approve, and Always returns `{decision: "always"}`. With `enum: ["once"]` there is no Always button.
- An elicitation with an empty form still shows "Always allow this session", and a repeat of the
  same message after it is answered without a card.

## Upstream features the user depends on

These are upstream's own features. The fork changes nothing in them, so there is no patch to carry
through a merge. They are listed because the user runs something on top of them that a merge can
break without a conflict.

### Workflows (Labs)

The user is about to build a bot that reviews pull requests and runs on T3 Workflows. It doesn't
exist yet, so no check here needs it. It will rely on:

- The `workflowsEnabled` setting, and `.ts` files loaded from `~/.t3/workflows/`, which will be a
  symlink to another folder.
- `every("1 minute")`, `sleep`, `step`, `start` with a `key`, `skip`, `store` and `within` pools.
- `agent.try` with `project`, a worktree `workspace`, `model` and `returns`, and with
  `thread: { threadId }` to continue a thread the workflow did not create.
- `pullRequests.wait` until `"checks"`, `pullRequests.read`, and `pullRequests.act(pr, "ready")`.
- Threads a workflow starts staying out of the sidebar.
- `t3 thread list --project <path> --json` giving each thread's `pullRequests[].url` and
  `providerInstanceId`.
- Runs surviving a server restart.

If the merge touches `apps/server/src/workflows/`, read its diff of `skills/t3-workflows/SKILL.md` and
`docs/user/workflows.md` too. A renamed option or a changed default shows up there first.

Still works if:

- In `apps/server/src/workflows/`, `Workflows.test.ts`, `WorkflowRuntime.test.ts`,
  `WorkflowStore.test.ts` and `WorkflowForge.test.ts` pass. They cover the setting, file loading,
  schedules, pools, `agent.try`, the wait on checks, and restarts. Their agents and git host are fakes.
- The `workflow agent replies` tests in `orchestration-v2/runtimeLayer.test.ts` pass. One continues a
  thread the workflow did not create.
- `cli/thread.test.ts` and `watchDirectoryReplacements.test.ts` in `apps/server/src/`, and
  `threadSearch.test.ts` in `packages/client-runtime/src/state/`, pass.
- `ready` in `packages/source-control-github/src/server/GitHubPullRequestApi.ts` still calls
  `MarkPullRequestReadyForReview`. No test sends it to GitHub. Don't try it on a real pull request.
- A throwaway workflow completes on a built server. Give the server its own `--base-dir` and port,
  never `~/.t3`, set `"workflowsEnabled": true` in its `userdata/settings.json`, and make its
  `workflows` folder a symlink. Write the file with `skills/t3-workflows/SKILL.md`:
  - An `every("1 minute")` workflow counts its ticks in `store` and calls `start` on a second workflow
    with the same `key` each time, then ends later ticks with `skip`. There is one run of the second
    workflow, however many ticks there were. Skipped runs only show with
    `t3 workflow list --status skipped`.
  - The second workflow sleeps 90 seconds. Restart the server during the sleep, and the run goes on.
  - Inside `within`, `agent.try` starts an agent on the cheapest model in a worktree and gets its
    `returns` back. Another `agent.try` continues a thread made with `t3 thread start` and gets an
    answer that needs that thread's earlier messages.
  - `pullRequests.wait` until `"checks"` and `pullRequests.read` answer for an already merged pull
    request. If the wait never ends, look in the server log first: a server that can't sign in to
    GitHub keeps asking once a minute.
- On that server, the sidebar shows the `t3 thread start` thread and not the one the workflow started.
  `t3 thread list --json` shows both, each with `providerInstanceId` and `pullRequests`.

If one of these breaks, don't work around it, in the fork or in the user's workflow files. Say in the
merge report which item in the first list changed, what upstream does now, and what that stops the bot
from doing. The user decides what happens next.
