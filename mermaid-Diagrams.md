Below are the two Mermaid diagrams extracted from the GitDigital Ethereum v1.2.0 high‑leverage additions. They are ready to be pasted into any Markdown file that supports Mermaid (GitHub, Notion, Obsidian, etc.).

---

1. System Architecture Diagram (End‑to‑End)

```mermaid
flowchart TB
    subgraph DevLayer["Developer & IDE Layer (Off-Chain)"]
        IDE["VS Code / JetBrains Plugin<br/>@gitdigital/grant-writer & gas-optimizer"]
        GH["GitHub Repository<br/>PRs · Issues · CI/CD Workflows"]
        Agent["@gitdigital/security-auditor<br/>Slither · Mythril · Aderyn (SARIF Reports)"]
        
        IDE -->|Drafts Proposal| GH
        Agent -->|Scans & Blocks PRs| GH
    end

    subgraph MiddlewareLayer["Middleware & Prover Layer"]
        CIAttestor["gitdigital-ci-attestor<br/>(GitHub Action)"]
        EAS["Ethereum Attestation Service (EAS)<br/>Issues Proof-of-Build Attestation"]
        
        GH -->|On Merge Event| CIAttestor
        CIAttestor -->|Publishes Commit Hash & Build Logs| EAS
    end

    subgraph SecurityGate["On-Chain Trust Gate"]
        Resolver["GitDigitalAttestationResolver.sol<br/>• Checks EAS Attestation validity<br/>• Enforces Security Holds<br/>• Calls Sanctions Screening Oracle"]
        Oracle["Sanctions Oracle<br/>(Chainlink / Chainalysis)"]
        
        EAS -->|Submits Attestation UID| Resolver
        Oracle <-->|OFAC / EU Address Check| Resolver
    end

    subgraph ExecutionLayer["Vault & Settlement Layer"]
        Escrow["GitDigitalEscrow.sol<br/>Locks ETH / ERC-20 / Streams"]
        Hook["GitDigitalGovernanceHook.sol<br/>$GD Staking & 70/30 Slashing"]
        Safe["Safe Multi-Sig Vault<br/>(Treasury Capital)"]
        
        Resolver -->|Validates Release Payload| Escrow
        Hook <-->|Validates Builder Stake| Escrow
        Escrow -->|Triggers Disbursal| Safe
        Safe -->|Disburses Payout| Developer([Developer Wallet])
    end

    subgraph CircuitBreaker["Emergency & Resilience Layer"]
        Timelock["GitDigitalTimelockController.sol<br/>(48-Hour Admin Delay)"]
        Pause["Global Emergency Pause<br/>(2-of-3 Multisig: Auditor, Admin, Watchdog)"]
        
        Timelock -->|Governs Configs| Resolver
        Pause -->|Freezes Payout Claims| Escrow
    end

    style DevLayer fill:#0f172a,stroke:#38bdf8,color:#fff
    style MiddlewareLayer fill:#1e1b4b,stroke:#818cf8,color:#fff
    style SecurityGate fill:#311b92,stroke:#a78bfa,color:#fff
    style ExecutionLayer fill:#064e3b,stroke:#34d399,color:#fff
    style CircuitBreaker fill:#7f1d1d,stroke:#f87171,color:#fff
```

---

2. Contributor Journey Diagram (5‑Phase Progression)

```mermaid
flowchart TD
    Start([New Contributor]) --> Sandbox
    
    subgraph Phase1["1. Proof-of-Learn"]
        Sandbox[Foundry Sandbox<br/>Fix intentional bugs]
        Sandbox --> PoL[Earn Proof-of-Learn<br/>EAS Badge]
        PoL --> Baseline[Baseline Reputation<br/>Index seeded]
    end
    
    Baseline --> Maint
    
    subgraph Phase2["2. Reliability Track"]
        Maint[Maintenance Pool<br/>Bug fixes · Docs · Deps]
        Maint --> Reliable[Milestone Delivery<br/>Rate > 90%]
        Reliable --> AURORA1[$AURORA begins<br/>accumulating]
    end
    
    AURORA1 --> QF
    
    subgraph Phase3["3. Community Signal"]
        QF[Quadratic Funding Rounds<br/>Micro-donations + Matching]
        QF --> Community[Genuine community<br/>support signal]
        Community --> AURORA2[$AURORA weight<br/>grows]
    end
    
    AURORA2 --> Inst
    
    subgraph Phase4["4. High-Impact Work"]
        Inst[Institutional RFPs<br/>& Large Grants]
        Inst --> Stake[$GD Stake required<br/>for large tickets]
        Stake --> Deliver[Verified delivery<br/>via Merge-to-Money]
    end
    
    Deliver --> Gov
    
    subgraph Phase5["5. Ecosystem Stewardship"]
        Gov[Mentorship + Governance]
        Gov --> Mentor[Guide newcomers<br/>Earn $GD + $AURORA multiplier]
        Mentor --> Vote[Stake $GD · Shape<br/>protocol parameters]
    end
    
    Vote --> Loop([Reputation compounds<br/>Cross-department perks via zk-LinkProof])
    
    style Start fill:#1a1a2e,stroke:#e94560,color:#fff
    style Loop fill:#0f3460,stroke:#e94560,color:#fff
    style PoL fill:#16213e,stroke:#0f3460,color:#fff
    style AURORA1 fill:#16213e,stroke:#0f3460,color:#fff
    style AURORA2 fill:#16213e,stroke:#0f3460,color:#fff
```

---

Both diagrams are taken directly from the v1.2.0 documentation. Use them to illustrate the protocol’s architecture and the contributor growth path. If you need a compact horizontal variant or additional tweaks, just ask!


Yes — here are Mermaid visuals you can paste into GitHub Markdown, Obsidian, Notion, or any Mermaid-capable viewer.

1. Getting the files and tracking changes

```mermaid
flowchart TD
    A[Start: Connect-Guard / connection-guard] --> B{How do you want the files?}
    B -->|No Git needed| C[GitHub Code button → Download ZIP]
    B -->|Recommended for dev| D[git clone https://github.com/gerolndnr/connection-guard.git]
    C --> E[Local project folder]
    D --> E
    E --> F{What changes do you want to inspect?}
    F -->|Full history| G[git log --oneline]
    F -->|Latest commit| H[git show]
    F -->|One file/dir history| I[git log --follow -- README.md<br/>git log -- src/]
    F -->|Compare commits| J[git diff commit1 commit2]
    F -->|Local uncommitted changes| K[git diff HEAD]
    G --> L[Review changes and continue development]
    H --> L
    I --> L
    J --> L
    K --> L
```

2. Git change-inspection workflow

```mermaid
sequenceDiagram
    participant You
    participant Git
    participant Repo as Local Repository
    participant GitHub

    You->>GitHub: Clone or download repository
    GitHub-->>Repo: Source files + full commit history
    You->>Git: git log --oneline
    Git-->>You: List of commits
    You->>Git: git show
    Git-->>You: Latest commit diff
    You->>Git: git log --follow -- README.md
    Git-->>You: History of that file
    You->>Git: git diff HEAD
    Git-->>You: Uncommitted local changes
    You->>Repo: Edit files
    You->>Git: git status
    Git-->>You: Modified/untracked files
```

3. Repository change flow

```mermaid
gitGraph
    commit id: "release 0.6.1"
    branch develop
    commit id: "0.6.2-SNAPSHOT"
    commit id: "feature work"
    commit id: "bug fix"
    checkout main
    merge develop tag: "next release"
```

4. Simple file/change map

```mermaid
mindmap
  root((connection-guard))
    Source files
      src/
      README.md
      CHANGELOG.md
    Get files
      Download ZIP
      git clone
    See changes
      git log
      git show
      git diff
      git status
    Continue work
      Edit locally
      Commit changes
      Push to fork/branch
```

If you want, I can also generate a Mermaid diagram specifically for the Connection Guard plugin architecture or for your local fork/branch workflow.



Great — here’s a continuation set. I’ll keep them practical and reusable. Where the diagram touches on internals I haven’t verified for connection-guard, I’ve marked it as a conceptual template you can adjust.

5. Plugin lifecycle (conceptual)

```mermaid
stateDiagram-v2
    [*] --> Installed
    Installed --> Enabled: admin enables plugin
    Enabled --> Configured: settings saved
    Configured --> Active: connections allowed
    Active --> Blocked: rule/condition triggered
    Blocked --> Active: condition cleared
    Active --> Disabled: admin disables
    Disabled --> Enabled: re-enabled
    Disabled --> [*]: uninstalled
```

6. Connection decision flow (conceptual)

```mermaid
flowchart TD
    A[Incoming connection attempt] --> B{Plugin enabled?}
    B -- No --> C[Allow connection<br/>default behavior]
    B -- Yes --> D{Rule matches?}
    D -- No --> C
    D -- Yes --> E{Condition satisfied?}
    E -- No --> C
    E -- Yes --> F[Block or restrict connection]
    F --> G[Log event]
    C --> G
    G --> H[Return result to caller]
```

7. Contributor workflow

```mermaid
flowchart LR
    A[Fork repo] --> B[Clone your fork]
    B --> C[Create feature branch]
    C --> D[Make changes]
    D --> E[Run tests / build]
    E --> F{Tests pass?}
    F -- No --> D
    F -- Yes --> G[Commit with clear message]
    G --> H[Push to fork]
    H --> I[Open pull request]
    I --> J[Review + CI checks]
    J -- Changes requested --> D
    J -- Approved --> K[Merge]
```

8. Build and release pipeline (template)

```mermaid
flowchart TD
    A[Push / PR] --> B[CI: checkout]
    B --> C[Build]
    C --> D[Run tests]
    D --> E{Tests green?}
    E -- No --> F[Fail build + notify]
    E -- Yes --> G{Branch?}
    G -- feature --> H[Report status on PR]
    G -- main --> I[Version bump / tag]
    I --> J[Publish artifact]
    J --> K[Update CHANGELOG]
    K --> L[Release]
```

9. Branching strategy

```mermaid
gitGraph
    commit id: "main"
    branch feature/x
    commit id: "work"
    commit id: "fix"
    checkout main
    merge feature/x
    branch release/0.6.x
    commit id: "0.6.2-SNAPSHOT"
    checkout main
    commit id: "next dev"
```

10. Troubleshooting flowchart

```mermaid
flowchart TD
    A[Problem with Connection Guard] --> B{Files present locally?}
    B -- No --> C[Clone or download ZIP]
    B -- Yes --> D{Build/test failing?}
    D -- Yes --> E[Check logs + CI output]
    E --> F{Dependency issue?}
    F -- Yes --> G[Update deps / clean build]
    F -- No --> H[Review recent commits]
    H --> I[git log / git show / git diff]
    D -- No --> J{Unexpected behavior?}
    J -- Yes --> K[Check configuration/rules]
    K --> L[Reproduce with minimal setup]
    L --> M[Open issue with logs + version]
    J -- No --> N[Continue development]
```

11. Issue triage flow

```mermaid
flowchart LR
    A[New issue] --> B{Reproducible?}
    B -- No --> C[Ask for more info]
    C --> B
    B -- Yes --> D{Bug or feature?}
    D -- Bug --> E[Label: bug]
    D -- Feature --> F[Label: enhancement]
    E --> G{Priority}
    F --> G
    G -- High --> H[Milestone: next release]
    G -- Normal --> I[Backlog]
    H --> J[Assign + fix]
    I --> J
```

12. Local dev environment map

```mermaid
mindmap
  root((Local dev))
    Repo
      src/
      tests/
      build files
      CHANGELOG.md
    Tooling
      Git
      Build tool
      Test runner
    Git commands
      status
      log
      diff
      show
      branch
    Outputs
      build artifacts
      test reports
      logs
```

13. End-to-end user journey (conceptual)

```mermaid
journey
    title Connection Guard user journey
    section Setup
      Install plugin: 3: Admin
      Enable plugin: 4: Admin
      Configure rules: 3: Admin
    section Runtime
      Connection attempt: 5: User
      Rule evaluated: 4: System
      Allow or block: 5: System
    section Maintenance
      Review logs: 3: Admin
      Update rules: 4: Admin
      Upgrade plugin: 3: Admin
```

14. Data/event flow (conceptual)

```mermaid
flowchart LR
    U[User / client] --> P[Connection Guard plugin]
    P --> R[Rule engine]
    R --> D{Decision}
    D -- allow --> S[Downstream service]
    D -- block --> X[Reject / error response]
    P --> L[(Logs)]
    R --> L
    S --> U
    X --> U
```

Want me to continue with:

· a CI/CD + Git command cheat-sheet diagram,
· a sequence diagram of a pull request review, or
· a diagram tailored to a specific feature (tell me which one and I’ll shape it)?


Here’s the continuation set. I’ve added a few extras beyond what I offered so you have a fuller toolkit.

15. CI/CD + Git command cheat-sheet

```mermaid
flowchart TD
    A[Local work] --> B[git status]
    B --> C[git add -p / git add .]
    C --> D[git commit -m "type: message"]
    D --> E[git push origin feature/x]
    E --> F[CI: build + test + lint]
    F --> G{Green?}
    G -- No --> H[Read CI logs]
    H --> I[git log --oneline / git show]
    I --> J[Fix locally]
    J --> C
    G -- Yes --> K[Open / update PR]
    K --> L[Review + approve]
    L --> M[git checkout main && git pull]
    M --> N[git merge --no-ff feature/x]
    N --> O[git push origin main]
    O --> P[Tag: git tag -a vX.Y.Z -m "release"]
    P --> Q[git push --tags]
```

16. Pull request review sequence

```mermaid
sequenceDiagram
    participant Author
    participant GitHub
    participant CI as CI Pipeline
    participant Reviewer

    Author->>GitHub: Push branch + open PR
    GitHub->>CI: Trigger checks
    CI-->>GitHub: Build/test/lint status
    GitHub->>Reviewer: Request review
    Reviewer->>GitHub: Read diff, leave comments
    alt Changes requested
        GitHub-->>Author: Notify
        Author->>Author: Address feedback
        Author->>GitHub: Push fixups
        GitHub->>CI: Re-run checks
        CI-->>GitHub: Updated status
        Reviewer->>GitHub: Re-review
    end
    Reviewer->>GitHub: Approve
    GitHub->>Author: Ready to merge
    Author->>GitHub: Squash & merge / merge commit
    GitHub->>CI: Post-merge build
    CI-->>GitHub: Deploy / release artifact
```

17. Feature-specific diagram — rule configuration (template)

```mermaid
flowchart TD
    A[Admin opens settings] --> B[Add rule]
    B --> C[Choose match type<br/>IP / host / pattern / tag]
    C --> D[Set condition<br/>allow / block / restrict]
    D --> E[Set priority + scope]
    E --> F[Save rule]
    F --> G[Validate syntax + conflicts]
    G --> H{Valid?}
    H -- No --> I[Show error, return to edit]
    I --> D
    H -- Yes --> J[Persist to config store]
    J --> K[Hot-reload rule engine]
    K --> L[Rule active at runtime]
```

18. Hotfix flow

```mermaid
flowchart LR
    A[Production bug reported] --> B[Create hotfix/x.y.z from tag]
    B --> C[Minimal fix]
    C --> D[Add regression test]
    D --> E[Build + test locally]
    E --> F[Push + open PR to release branch]
    F --> G[Fast-track review]
    G --> H[Merge + tag patch release]
    H --> I[Back-merge into main]
    I --> J[Deploy + monitor]
```

19. Rollback decision tree

```mermaid
flowchart TD
    A[Problem after release] --> B{Root cause known?}
    B -- No --> C[Roll back to last known good tag]
    C --> D[Restore config/db if needed]
    D --> E[Investigate in staging]
    B -- Yes --> F{Quick safe fix?}
    F -- Yes --> G[Hotfix forward]
    F -- No --> C
    E --> H[Prepare proper fix]
    G --> I[Verify + close]
    H --> I
```

20. Testing pyramid

```mermaid
flowchart TD
    A[Unit tests<br/>fast, many] --> B[Integration tests<br/>plugin + host]
    B --> C[End-to-end tests<br/>real connection scenarios]
    C --> D[Manual smoke tests<br/>release candidate]
    style A fill:#c8f7c5
    style B fill:#fff3b0
    style C fill:#ffd6a5
    style D fill:#ffadad
```

21. Commit message convention flow

```mermaid
flowchart LR
    A[Change staged] --> B{What kind?}
    B -- Fix --> C["fix: short description"]
    B -- Feature --> D["feat: short description"]
    B -- Docs --> E["docs: short description"]
    B -- Refactor --> F["refactor: short description"]
    B -- Chore --> G["chore: short description"]
    B -- Breaking --> H["feat!: description<br/>+ BREAKING CHANGE footer"]
    C --> I[Commit]
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I
```

22. Git undo / recovery decision tree

```mermaid
flowchart TD
    A[I need to undo something] --> B{Already pushed?}
    B -- No --> C{What to undo?}
    C -- Unstaged file --> D[git restore file]
    C -- Staged file --> E[git restore --staged file]
    C -- Last commit, keep changes --> F[git reset --soft HEAD~1]
    C -- Last commit, drop changes --> G[git reset --hard HEAD~1]
    B -- Yes --> H{Safe path?}
    H -- Revert commit --> I[git revert commit]
    H -- Fix forward --> J[New commit with fix]
    H -- Force rewrite --> K[git push --force-with-lease<br/>only on your own branch]
    D --> L[Done]
    E --> L
    F --> L
    G --> L
    I --> L
    J --> L
    K --> L
```

23. Dependency upgrade flow

```mermaid
flowchart TD
    A[Dependabot / manual alert] --> B[Check changelog + semver]
    B --> C{Major?}
    C -- No --> D[Bump version + build]
    C -- Yes --> E[Read migration notes]
    E --> F[Branch + upgrade + fix API changes]
    F --> D
    D --> G[Run full test suite]
    G --> H{Green?}
    H -- No --> I[Investigate / pin / patch]
    I --> G
    H -- Yes --> J[Open PR with notes]
    J --> K[Merge + monitor]
```

24. Issue-to-release lifecycle

```mermaid
stateDiagram-v2
    [*] --> Reported
    Reported --> Triaged: labels + priority
    Triaged --> InProgress: assigned + branch
    InProgress --> InReview: PR opened
    InReview --> ChangesRequested: review feedback
    ChangesRequested --> InProgress
    InReview --> Merged: approved
    Merged --> InRelease: shipped in tag
    InRelease --> [*]
    Triaged --> Deferred: backlog
    Deferred --> InProgress: picked up
```

25. Overall project mental model

```mermaid
mindmap
  root((connection-guard))
    Inputs
      Issues
      PRs
      Feature requests
    Workflow
      Branch
      Commit
      PR
      Review
      Merge
    Quality
      Unit
      Integration
      E2E
      Lint
    Release
      Version bump
      CHANGELOG
      Tag
      Publish
    Ops
      Logs
      Rollback
      Hotfix
      Upgrade deps
```

If you’d like, next I can do:

· a Mermaid-only “one-page dashboard” combining the most useful diagrams into a single page,
· a diagram set for a specific feature (tell me which: rule engine, logging, settings UI, connection lifecycle, etc.), or
· PlantUML / ASCII variants of any of these for tools that don’t render Mermaid.
