# Contributing to Cyberverse O3DE

## Propose a change

1. Fork [Monster-Gaming-ai/cyberverse-o3de](https://github.com/Monster-Gaming-ai/cyberverse-o3de/fork) using your own GitHub account. Install Git LFS before cloning. Follow the [engine setup guide](https://github.com/Monster-Gaming-ai/cyberverse-o3de/blob/main/README.md).
2. Create a short-lived branch from **main**. Keep the change focused. Make a draft pull request early if the design or test approach needs discussion.
3. Follow the upstream [code of conduct](https://github.com/o3de/o3de/blob/development/CODE_OF_CONDUCT.md) and [contribution and sign-off guidance](https://github.com/Monster-Gaming-ai/cyberverse-o3de/blob/main/CONTRIBUTING.md). Preserve attribution and the existing notices. Sign off only on work you can certify.
4. Open the pull request against **Monster-Gaming-ai/cyberverse-o3de → main**. Include the starting revision, platform, reproduction steps and test results. If a check could not run, say which one and why. Include before and after evidence for changes to visuals, sound, accessibility or performance.
5. Document the source and license of new code, tools, dependencies and assets. Explain what ships in the runtime. Keep private material and credentials out of the public repository and its history. Use redistributable examples. Discuss new dependencies before adding them.

## Review and merge

Community review is welcome. Resolve review discussions on the current diff. @Excrothe alone decides whether to merge into the official Cyberverse branch. Approval by another reviewer does not authorize a merge. The accepted pull request records the decision and revision. Propose a revert through the same process if a regression appears.

## Proposing a change upstream

Flag broadly useful fixes in the pull request. Keep them separable from Cyberverse-specific work. @Excrothe decides whether the project should submit a particular patch upstream. The maintainer prepares that patch on a clean branch from the appropriate O3DE base, preserves authorship and sign-offs, checks the outgoing diff and runs the relevant upstream tests. Record the decision and any upstream link in the originating pull request.

This policy covers submissions made on behalf of this project. Independent contributors retain their rights under applicable licenses. Upstream maintainers control acceptance into O3DE.
