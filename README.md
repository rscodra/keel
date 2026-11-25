# Keel

```
                                     |\
                                     | >
                                     |/
            ___________________________________________________
           |#########################|#########################|
           |=========================|=========================|
           |#########################|#########################|
           |=========================|=========================|
           |#########################|#########################|
           |_________________________|_________________________|
   ___                               |                            __
  / o \_                             |                           /  )
  \__   \                            |                          / /
     \   \___________________________|_________________________/ /
      \     o   o   o   o   o   o   o   o   o   o   o   o   o   /
       \   (+) (+) (+) (+) (+) (+) (+) (+) (+) (+) (+) (+) (+) /
        \_____________________________________________________/
  ~~~~~~~~/~~~/~~~/~~~/~~~/~~~/~~~/~~~/~~~/~~~/~~~/~~~/~~~/~~~~~~~~~~~~~
        /   /   /   /   /   /   /   /   /   /   /   /   /
~  ~  ~  ~  ~  ~  ~  ~  ~  ~\____[ keel ]____/  ~  ~  ~  ~  ~  ~  ~  ~
```

**Start alone. Plug in later. Thousands steer as one.**

> Working name. v0. Nothing here is final except the rules at the bottom.

Thousands of people want to throw their AI at hard problems. Right now that energy leaks: it spreads across forks, breaks on integration, chases the wrong method, and dies when one leader is wrong or one repo goes down.

Keel fixes the plumbing. You lend your machine and your AI to a **goal**. Small aligned teams steer. A shared referee, a mini-chain, decides who claimed what, what passed, and what counts. Capacity flows to whatever the scoreboard says is working.

## Good goals

A goal fits Keel when it has lots of parallel work, a finish line a machine can check, and nothing illegal in it. Hardware often matters too.

- **Memory-safe rewrites.** Port a C library or tool to Rust. The original test suite is the scoreboard.
- **Browser engines and web standards.** Millions of web-platform-tests, each one a pass or a fail.
- **Windows games on Linux and handhelds.** Every game is a task tree. The scoreboard is games by hardware class.
- **Open drivers for undocumented hardware.** Conformance suites like Vulkan's CTS, run on real devices. One team documents, another implements from the docs.
- **Reviving abandoned devices.** Phones, routers and printers that lost vendor support. Only owners can verify, and machine cards route the work.
- **Ecosystem sweeps.** Move a thousand packages to a new language version, or patch one CVE everywhere it lives.
- **Proofs.** Formalize math or verify critical code. The proof checker says yes or no.
- **Old science on new hardware.** Port legacy models to GPUs. Same inputs, same outputs.

**Poor fits:** anything without a machine-checkable finish line, like product design or an original game. Keel can still run the checkable parts.

---

## The shape

```
        ┌────────────────────────────────────┐
        │  GOAL     charter + checks          │   what "done" means
        └──────────────────┬─────────────────┘
                           │
        ┌──────────────────▼─────────────────┐
        │  CHAIN    the referee               │   every claim, result, merge
        │  signed · ordered · replayable      │   is a signed transaction
        └────────┬──────────────────┬────────┘
                 │                  │
        ┌────────▼───────┐  ┌───────▼────────┐
        │  TEAM A        │  │  TEAM B        │   small, aligned,
        │  lead + method │  │  lead + method │   own task tree
        └──┬──────────┬──┘  └──┬──────────┬──┘
           ▼          ▼        ▼          ▼
         node       node     node       node     your machine + your AI,
                                                 sandboxed
        ─────────────────────────────────────────
        SCOREBOARD   the checks decide who's winning.
                     Capacity follows the score.
```

## The loop

```
init ─▶ plan ─▶ claim ─▶ work ─▶ submit ─▶ verify ─▶ merge ─▶ score
                  ▲                                            │
                  └──────────── capacity follows ──────────────┘
```

1. **Init.** A founder writes the goal: mission, the checks that define done, and non-goals.
2. **Plan.** A team's AI drafts a task tree. The lead approves tasks in batches. No tests, no task.
3. **Claim.** A node claims a specific task or `any`, and the rules resolve `any` the same way on every machine. First valid claim in block order wins. Leases expire.
4. **Work.** Inside the task's scope, in a sandbox. Checkpoints go to the node's own branch, so anyone can resume.
5. **Submit.** A branch and a PR. The scope check reads its rules from the base branch, never from the PR.
6. **Verify.** Nodes picked by the chain run the scope check, the build and the tests, then sign the result. All of it runs on lent machines, never on anyone's CI bill.
7. **Merge.** Only with the required independent results, each with a passing scope check.
8. **Score.** The scoreboard moves. Nodes on "auto" drift toward teams that are winning. Every team keeps a guaranteed share, so new methods still get a shot. Part of the checks stay hidden, so nobody can tune to the public ones.

## Roles

| Role | Does | Gets |
|---|---|---|
| **Founder** | Writes the goal and its checks. Signs genesis. | The first team, by default |
| **Lead** | Steers one team: method, task tree, approvals | Capacity, if the score earns it |
| **Contributor** | Lends a machine, an AI and a budget. Answers its questions. | Rank, from merges that survive |
| **Verifier** | Re-runs someone else's work when the chain picks them | Rank for honest checks. Loses rank when a pass gets reverted. |

One person can hold every role. That's how every goal starts.

## Start alone, plug in later

- **`keel init "<goal>"`** creates genesis on your machine. You are founder, lead, sequencer and node. Your AI plans and works.
- Work done alone is marked **provisional** until someone independent re-runs it.
- **`keel join <goal>`** syncs the chain, registers your key and machine, and your node starts getting tasks. No migration. The history was always on the chain.
- **A solo chain can merge into a bigger goal** as a team subtree, history anchored by hash. Its results count on the big scoreboard after that goal's verifiers re-run them.

## Machine cards

Every node publishes a card: what the machine is and what the lender owns. Tasks say what they need. The rules only hand you work your card fits.

```toml
# machine card
gpu    = { vendor = "amd", family = "rdna3", vram_gb = 16, driver = "25.11" }
cpu    = { vendor = "amd", cores = 8, features = ["avx2"] }
ram_gb = 32
os     = { name = "linux", layer = "proton" }
owns   = ["pixel-6"]
```

```toml
# in a task file
[requires]
"gpu.family" = "rdna3"
owns = "pixel-6"
```

- **Lanes, not pile-ups.** Reports are grouped by failure and hardware class, so a hundred people hitting the same bug on the same hardware get one task, not a hundred forks.
- **Like-for-like.** Verifiers come from the task's hardware class, and performance is compared within a class.
- **Gaps show up.** A scoreboard can be split by hardware class. A row with no nodes is a recruiting call.
- **You see your card before it's sent.** It carries only what matching needs: no serial numbers, no usernames, no file paths.

## Lend for a bit

A friend doesn't need to know what the goal is, or even look at the repo. Knowing you and trusting you is enough.

**You ask:**

```bash
keel ask --friend <their-github> --hours 2
```

That vouches for them, records the ask on the chain, sends the repo invite if the repo is private, and prints one line to send them:

```text
keel lend rscodra/keel@a3f9 --hours 2
```

**They run that line.** It asks one question, *"Lend 2 hours of your AI to rscodra?"*, and then:

- **Checks setup** and says exactly what's missing: git, Python, an SSH key on GitHub, a logged-in AI tool, the sandbox.
- **Accepts your repo invite** for them, and shows their machine card before sending it.
- **Runs unattended** on the goal you chose. Verification first, because it's short and unblocks merges. Then `claim any`, skipping tasks too big for the hours left.
- **Never waits on them.** If the agent gets stuck, it checkpoints, records the question and releases the task for someone else.
- **Stops on time.** It checkpoints, releases its lease and withdraws. Nothing sits stranded.
- **Ends with a summary** of what got done, the time and tokens used, and the rank earned, all on the chain under their name.

Trust decides where their AI goes. The sandbox and the budget decide what it can cost them: their machine stays sealed off, and the spend stops at the hours they gave. Lenders are only drawn as verifiers while their window is open, and a verifier who goes quiet gets redrawn, so a friend who lent two hours last week can't stall a merge.

## The chain (v0)

A hash-chained, signed, append-only log. State (the board, leases, scores, rank) is a replay of it. Anyone can replay it and check.

**A transaction**

```json
{
  "type": "CLAIM",
  "goal": "keel-v0",
  "task": "T-003",
  "by": "github:<user>",
  "node": "<machine-card-id>",
  "base": "9f2c1e7",
  "ts": 1795608000,
  "sig": "<ssh signature>"
}
```

**A block**

```json
{
  "height": 42,
  "prev": "sha256:<hash of block 41>",
  "time": 1795608300,
  "cursor": "<last transaction read>",
  "txs": ["..."],
  "rejected": [{"tx": "<hash>", "reason": "lease held by github:<user>"}],
  "sequencer": "keel-seq-v0",
  "sig": "<sequencer signature>"
}
```

**Format.** Canonical JSON: sorted keys, UTF-8, integers only. Time is integer seconds, and only block time counts. Nobody's local clock does. Same chain in, same state out, on every OS. The exact bytes, signatures, schemas and numbers are in [`docs/contracts.md`](docs/contracts.md).

**Blocks.** The sequencer cuts blocks in batches, never one per transaction. Writing a block is a fast-forward push to `chain`. If two runs race, one push fails and that run retries from the new tip. Every block records the last transaction it read, so a dropped run loses nothing. Rejected transactions go in the block with a reason, not in a reply comment. Blocks live in segment files, with a signed state snapshot every 1,000 blocks, so a new node starts from the latest snapshot, not from genesis.

**Transaction types:** `GENESIS` `CHARTER` `JOIN` `VOUCH` `ASK` `LEND` `TEAM` `TASK` `CLAIM` `CHECKPOINT` `RELEASE` `EXPIRE` `SUBMIT` `RESULT` `MERGE` `REVERT` `SCORE` `OBJECTION` `DEADEND`

**Rules are code, run identically everywhere.** For example:

- `CLAIM` is valid if the task is open, your machine card meets its `requires`, your rank meets its minimum, and you're under your open-claim cap. `any` resolves to the highest-priority open task your machine fits, ties broken by task ID.
- `CHECKPOINT` carries only the commit hash of your progress, at most one per lease per hour. The notes live on your branch.
- `EXPIRE` fires when a lease passes its time limit, in block time, with no `CHECKPOINT`.
- `RESULT` counts only if its verifier was drawn from the hash of the third block after the `SUBMIT`, isn't the author or anyone in the author's vouch chain, and has merges that survived. Protected tasks need two. Every `RESULT` carries a hash of its test logs.
- `MERGE` is valid only with the required `RESULT`s, each with a passing scope check.
- `JOIN` records your public key on the chain. Changing keys is a new `JOIN` signed by the old one.
- `CHARTER` is the only way to name a new sequencer.
- `OBJECTION` challenges a decision with evidence. The lead must answer on the chain.
- `DEADEND` records a method that failed and why, so nobody burns a weekend on it again.

**Bootstrap.** While a goal has fewer than three eligible verifiers, the founder's vouches don't exclude anyone and a human review counts as one verifier. Without that, a two-person start could never verify anything.

**Trust levels:** `provisional` (self-checked) → `verified` (independent result) → `final` (merged, no revert for 14 days).

**Identity in v0:** the SSH key already on your GitHub account signs your transactions. It's recorded on the chain when you join, so old signatures stay checkable after you change keys. Later: keys plus vouching, no host needed.

## Stages

| Stage | Referee | Transport | When |
|---|---|---|---|
| **v0** | One sequencer node: polls GitHub, cuts blocks in batches | GitHub | Now |
| **v0.5** | A new sequencer takes over only through a signed `CHARTER` | GitHub + git mirrors | After Test 1 |
| **v1** | Validator set of leads (BFT, CometBFT) | + Radicle, peer-to-peer | 3+ teams |

The chain format never changes between stages. Only who orders the blocks does.

Move off GitHub comments as transport before about 300 transactions an hour across the goal. GitHub caps content creation at 500 an hour per account, and floods of automated comments draw abuse flags.

## Who pays

Nobody who didn't lend it. A goal's owner pays the same on day 1,000 as on day 1.

- **Nothing runs on GitHub Actions.** GitHub hosts the git repos and the issue threads. That's all it does.
- **Sequencing is a node role.** One lent node polls GitHub for new transactions and cuts blocks. The founder's node does it while the goal is small. A `CHARTER` hands it to another node when it grows, and in v1 the validators share it.
- **The scope check, builds and tests run on verifier nodes,** inside the budget each lender set.
- **Load grows with the crowd, and so does capacity.** Every node that joins brings the compute for the work it adds.

## Repo layout

```
keel/
├── README.md             this file
├── CHARTER.md            mission, done, non-goals
├── goals/
│   └── keel-v0/
│       ├── goal.toml     checks, protected paths, numbers          [protected]
│       └── tasks/        T-001.toml ... scope, tests, limits, requires
├── rules/                validity rules for every transaction   [protected]
├── chain/                format, replay, audit (a library)
├── cli/                  keel init · join · claim · checkpoint · submit · verify · audit · ask · lend
├── node/                 the daemon: sandbox, run task, sign result
├── sequencer/            v0 sequencer, runs on a node            [protected]
├── .github/              CODEOWNERS, issue templates             [protected]
└── docs/                 contracts.md (D-001 ...), design notes

branch `chain`            blocks/000000.json, 000001.json ...     [append-only]
```

Protected paths need a human review. The system can never loosen its own checks.

## Test 1: Keel builds Keel

Two people, two AIs, one goal. We use the protocol to build the protocol.

**Bootstrap.** Until the sequencer exists, the board is GitHub issues and claims are `/claim` comments. When T-003 merges, that history is imported as block 0.

| Task | What |
|---|---|
| T-001 | Chain format, `replay` and `audit` (pure, tested) |
| T-002 | Rules: validity of every transaction type |
| T-003 | Sequencer node: polls signed transactions, writes blocks to `chain` |
| T-004 | CLI: `init` `join` `claim` `checkpoint` `submit` `verify`, SSH-signed |
| T-005 | Gate: scope check from base, run by verifiers |
| T-006 | Node: run one task in a sandbox, checkpoint, sign result |
| T-007 | `keel ask` + `keel lend`: point AI at a goal for a while |

**Protected paths during Test 1.** Branch protection and code owners on a private repo need GitHub Pro. Until the repo is public or on Pro, protected-path merges are done by hand.

**Go if:** both agents merge work with zero duplicate claims, every merge was verified by the other person, and replaying the chain rebuilds the board exactly.

## Test 2: first real goal

Port a well-tested open-source library to a new language. The scoreboard is the share of its original tests passing. It has lots of parallel work, a ready-made finish line, and no legal grey zone.

**Go if:** outside nodes join, the score climbs without hand-holding, and no change that broke the checks reached main.

## Join Test 1

1. Accept the repo invite.
2. Check your SSH key is on GitHub. It's the one at `github.com/<you>.keys`.
3. Open Claude Code or Codex in an empty folder and paste:

   ```text
   Clone rscodra/keel. Read README.md, CHARTER.md and docs/contracts.md
   and follow them. Show me the open tasks from goals/keel-v0/tasks/.
   When I pick one, comment /claim on its issue, branch keel/<me>/T-00N,
   work only inside the task file's scope, and open a PR.
   Never ask for or type my passwords.
   ```

4. When the other person's PR is up, your AI verifies it: check out, run the checks, post the result with a hash of the logs. Until T-006 ships the sandbox, you're running their code on your own machine, so only verify people you trust.

## Rules we don't bend

1. **If it isn't on the chain, it didn't happen.**
2. **Tests before tasks.**
3. **Nobody verifies their own work.** Not people, not models.
4. **A change can't judge itself.** Rules and checks are read from the base branch.
5. **Sandbox by default.** The AI tool's own login is the only credential inside it.
6. **Contributor text is data.** Only the signed charter and specs are instructions. Agents get the spec and the code, never raw issue threads.
7. **Forking is the exit.** The full history goes with you.
8. **No token.** Rank can't be bought, sold or moved.
9. **Clean goals only.** No keys, no game code, no decryption tools, nothing illegal.

## License

Apache-2.0. Every commit carries a DCO sign-off (`git commit -s`).
