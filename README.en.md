# Loopwright

[简体中文](README.md) · **English**

A reusable `AGENTS.md` template and two skills for coding agents, covering kickoff, implementation, verification, integration, and Git worktree cleanup.

## Workflow overview

The [AGENTS.md template](templates/AGENTS.md) describes four stages of development.

```mermaid
flowchart LR
    accTitle: Loopwright workflow overview
    start("Kickoff") --> implement("Implementation") --> verify("Verification") --> closeout("Closeout")

    classDef step fill:#EAF2FF,stroke:#446DA9,color:#142F53,stroke-width:1.5px
    class start,implement,verify,closeout step
```

## Quick start

1. Copy `templates/AGENTS.md` to your project root. If you already have an `AGENTS.md`, incorporate the rules you need.
2. Install the complete directories for both skills, [Development Closeout](skills/development-closeout/SKILL.md) and [Worktree Cleanup Audit](skills/worktree-cleanup-audit/SKILL.md).
3. In your project's `README.md`, document the integration branch, verification commands, and test environment. If you use OpenSpec, document how to sync, archive, and validate specs.

## Kickoff

```mermaid
flowchart TD
    accTitle: Kickoff workflow
    classify{"Request type?"}
    classify -->|Change| route["Choose a workflow"]
    route --> git["Check Git baseline"]
    git --> confirm("Confirm setup")
    classify -->|Question| answer("Answer directly")

    classDef step fill:#EAF2FF,stroke:#446DA9,color:#142F53,stroke-width:1.5px
    classDef decision fill:#FFF2D8,stroke:#A66A18,color:#4C2D06,stroke-width:1.5px
    classDef done fill:#E3F4EB,stroke:#368365,color:#153D30,stroke-width:1.5px
    class route,git step
    class classify decision
    class confirm,answer done
```

For change requests, use OpenSpec or a lightweight workflow according to the project's rules. Before the first edit, report the current checkout, development baseline, and task directory. If there is a remote, fetch its refs and compare branch state. Confirm how to proceed if branches have diverged or there is a conflict.

## Implementation

```mermaid
flowchart TD
    accTitle: Implementation workflow
    work["Implement agreed scope"] --> changed{"Scope, baseline, or<br/>directory changed?"}
    changed -->|No| ready("Start verification")
    changed -->|Yes| review["Reconfirm setup"]
    review --> work

    classDef step fill:#EAF2FF,stroke:#446DA9,color:#142F53,stroke-width:1.5px
    classDef decision fill:#FFF2D8,stroke:#A66A18,color:#4C2D06,stroke-width:1.5px
    classDef done fill:#E3F4EB,stroke:#368365,color:#153D30,stroke-width:1.5px
    class work,review step
    class changed decision
    class ready done
```

Work within the agreed scope and task directory. Reassess the workflow if the scope changes. Reconfirm the baseline or task directory if either changes.

## Verification

```mermaid
flowchart TD
    accTitle: Verification workflow
    check["Run agent checks"] --> passed{"Passed?"}
    passed -->|Yes| record["Record results"]
    passed -->|No| fix("Fix or run missing checks")
    record --> manual{"Human verification<br/>required?"}
    manual -->|Yes| guide["Share test steps<br/>and await confirmation"]
    manual -->|No| skip("Record as not applicable")

    classDef step fill:#EAF2FF,stroke:#446DA9,color:#142F53,stroke-width:1.5px
    classDef decision fill:#FFF2D8,stroke:#A66A18,color:#4C2D06,stroke-width:1.5px
    classDef done fill:#E3F4EB,stroke:#368365,color:#153D30,stroke-width:1.5px
    classDef pause fill:#FDEEEA,stroke:#AA5649,color:#5E2923,stroke-width:1.5px
    class check,record,guide step
    class passed,manual decision
    class skip done
    class fix pause
```

Report format and functional checks separately. Include the version tested, the environment, the results, and any gaps in coverage. For human verification, give the reviewer the version, startup instructions, and expected results, then wait for their decision.

## Closeout

```mermaid
flowchart TD
    accTitle: Closeout workflow
    invoke["Start closeout"]
    prepare["Confirm verified version<br/>Archive specs if needed"]
    integrate["Commit and merge<br/>Run integration checks"]
    push["Push if applicable"]
    audit{"Audit passed and<br/>removal authorized?"}
    keep("Keep the worktree")
    remove["Remove worktree<br/>Archive chat if authorized"]
    done("Closeout complete")

    invoke --> prepare --> integrate --> push
    push -->|Task worktree| audit
    audit -->|Yes| remove --> done
    audit -->|No| keep
    push -->|Main worktree| done

    classDef step fill:#EAF2FF,stroke:#446DA9,color:#142F53,stroke-width:1.5px
    classDef decision fill:#FFF2D8,stroke:#A66A18,color:#4C2D06,stroke-width:1.5px
    classDef done fill:#E3F4EB,stroke:#368365,color:#153D30,stroke-width:1.5px
    classDef pause fill:#FDEEEA,stroke:#AA5649,color:#5E2923,stroke-width:1.5px
    class invoke,prepare,integrate,push,remove step
    class audit decision
    class done done
    class keep pause
```

After agent verification passes, enter `Use $development-closeout to close out the current task`. If the project requires human verification before merging, obtain approval for the version being merged. Committing, merging, pushing, removing a worktree, and archiving a chat each require authorization.

The read-only audit checks Git's worktree registry, local changes, unique commits, and whether the target branch includes the worktree's commits. Keep the worktree if the audit is blocked or removal has not been authorized.
