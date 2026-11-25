# Contracts

Every task builds to these. If a task needs something this file doesn't say, raise an `OBJECTION` on the task's issue. Don't invent it. Changes to this file need a human review.

---

## D-001 · Stack

- **Python 3.11+, standard library only.** Nothing to install beyond Python and git.
- **Config files are TOML** (`tomllib` reads them). Data on the chain is JSON.
- **Signing and verifying call `ssh-keygen`** (OpenSSH 8.1 or newer, check with `ssh -V`). Python's standard library can't verify SSH signatures, so we don't try. Ed25519 keys are recommended.
- **Tests use `unittest`.** Each area has `tests/<area>/` with an `__init__.py`. The goal's checks run `python -m unittest discover -s tests -t .`
- **It must run on Windows, macOS and Linux.** Use `pathlib`, never hard-coded separators.

## D-002 · Envelope, bytes, signatures

**Canonical bytes.** Every hash and signature is over:

```python
json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False).encode("utf-8")
```

Integers only. A float anywhere makes the object invalid.

**Transaction**

```json
{
  "v": 1,
  "type": "CLAIM",
  "goal": "keel-v0",
  "by": "github:<login>",
  "node": "sha256:<hash of the machine card>",
  "ts": 1795608000,
  "body": { "task": "T-003", "base": "<commit>" },
  "sig": "<armored SSH signature>"
}
```

- `sig` signs the canonical bytes of the transaction **without** its `sig` field: `ssh-keygen -Y sign -n keel-tx -f <key>`.
- Verify with `ssh-keygen -Y verify -n keel-tx -I github:<login> -f <allowed_signers>`. The allowed-signers file is built from the keys in `JOIN` transactions on the chain, never from a live GitHub lookup.
- The transaction id is `sha256:` plus the hex digest of the canonical bytes **with** `sig`.
- `ts` is the signer's own clock and is informational only. Rules use block time.

**Block**

```json
{
  "v": 1,
  "height": 42,
  "prev": "sha256:<id of block 41>",
  "time": 1795608300,
  "cursor": "<last inbox comment id read>",
  "txs": [ { "...": "transactions, in order" } ],
  "rejected": [ { "tx": "sha256:<id>", "reason": "lease held by github:<login>" } ],
  "sequencer": "github:<login>",
  "sig": "<armored SSH signature, namespace keel-block>"
}
```

- The block id is `sha256:` of the canonical bytes **with** `sig`. Block 0 has `"prev": null`.
- `time` must be greater than the previous block's `time`.

**Storage** on branch `chain`:

```
blocks/000000-000999.jsonl     one block per line, canonical JSON
blocks/001000-001999.jsonl
snapshots/001000.json          {"height", "state", "sig"} signed with namespace keel-snapshot
```

A snapshot's `state` is the full board state after that height. `keel audit` checks that a full replay produces it.

**Command names.** `keel audit` checks the chain itself: hashes, signatures, snapshots. `keel verify <pr>` checks someone's work and posts a `RESULT`. The chain code lives in `chain/` as a library, and the CLI in `cli/` only calls it.

## D-003 · Transport

- **One inbox issue per goal.** For `keel-v0` that's issue #7, labeled `keel:inbox`.
- **One transaction per comment.** The first line is exactly `KEEL-TX v1`, followed by the transaction as a fenced `json` block. The sequencer ignores every other comment. Agents never read the inbox.
- **Order is comment id, ascending.** The block's `cursor` is the last comment id read.
- A comment edited after it was read is ignored. A comment deleted after inclusion changes nothing, because the block already holds the transaction.
- **Checkpoint notes live on the node's branch** `keel/<login>/T-<id>`. Only the commit hash goes on the chain.
- **Bootstrap:** until T-003 merges, claims are `/claim` comments on the task issues and humans apply them. T-003 imports that history as block 0, marked `provisional`.

## D-004 · Schemas

### Transaction bodies

| Type | Body | Signed by |
|---|---|---|
| `GENESIS` | `{goal, charter: "sha256:<CHARTER.md>", founder}` | founder |
| `CHARTER` | `{sequencer, leads: [..], params: {..}}` | founder (v0) |
| `JOIN` | `{key: "<ssh public key>", card: {machine card}}` | that key, or the old key when rotating |
| `VOUCH` | `{who}` | voucher |
| `TASK` | `{id, file: "goals/<goal>/tasks/<id>.toml", commit}` | a lead |
| `CLAIM` | `{task: "<id>" or "any", base, budget_s}` | claimant |
| `ASK` | `{friend, hours, for, expires}` | founder or a lead |
| `LEND` | `{until, for: "verify" \| "build" \| "any", ask}` | lender; `until` = now withdraws |
| `CHECKPOINT` | `{task, commit}` | lease holder |
| `RELEASE` | `{task}` | lease holder |
| `EXPIRE` | `{task, holder}` | sequencer |
| `SUBMIT` | `{task, pr, head, base}` | lease holder |
| `RESULT` | `{task, head, pass, scope_pass, logs: "sha256:<log>"}` | verifier |
| `MERGE` | `{task, pr, commit}` | a lead |
| `REVERT` | `{task, commit, reason}` | a lead |
| `OBJECTION` | `{ref, evidence}` | anyone joined |
| `DEADEND` | `{ref, reason}` | a lead |

`TEAM` and `SCORE` arrive with Test 2.

### Task file: `goals/<goal>/tasks/T-xxx.toml`

```toml
id = "T-001"
title = "Chain format + replay / audit"
priority = 1          # lower goes first
protected = false     # true: needs a protected review (see D-005)
min_rank = 0
depends_on = []
spec = "https://github.com/rscodra/keel/issues/1"
estimate_hours = 2    # optional, default 2; lenders on a short budget skip bigger tasks

[requires]            # machine card match, empty = any machine

[scope]
allow = ["chain/", "tests/chain/", "tests/__init__.py"]

[acceptance]
must_pass = ["tests"]
max_diff_lines = 450
```

### Goal file: `goals/<goal>/goal.toml`

Holds the goal's id, founder, protected paths, checks and the numbers in D-005.

### Machine card

```json
{
  "gpu":  { "vendor": "amd", "family": "rdna3", "vram_gb": 16, "driver": "25.11" },
  "cpu":  { "vendor": "amd", "cores": 8, "features": ["avx2"] },
  "ram_gb": 32,
  "os":   { "name": "linux", "layer": "proton" },
  "owns": ["pixel-6"]
}
```

**Matching `requires`:** keys are dotted paths into the card. A string or number must be equal. If the card's value is a list, the required value must be in it. A string starting with `>=` is a numeric minimum, for example `ram_gb = ">=16"`.

## D-005 · Numbers and rules

The values below are defaults. Each goal sets its own in `goal.toml` under `[params]`.

| Param | Default |
|---|---|
| `lease_hours` | 24 |
| `open_claim_cap` | 2 |
| `checkpoint_min_interval_s` | 3600 |
| `min_block_interval_s` | 60 |
| `verifier_delay_blocks` | 3 |
| `verifiers_default` | 1 |
| `verifiers_protected` | 2 |
| `verify_timeout_hours` | 12 |
| `vouch_chain_depth` | 2 |
| `final_after_days` | 14 |
| `snapshot_every` | 1000 |
| `transport_max_tx_per_hour` | 300 |

**Rank** never drops below 0:

- +1 for each of your merges that reaches `final`.
- +1 for each pass you signed on a change that reaches `final`.
- −2 for each of your merges that gets reverted.
- −2 for each pass you signed on a change that gets reverted.

**Eligible verifier** for a `SUBMIT`: joined, holding an open `LEND` for `verify` or `any` at draw time, rank ≥ 1, not the author, and not within `vouch_chain_depth` vouches of the author, counting vouches in either direction.

**Redraw.** If a drawn verifier posts no `RESULT` within `verify_timeout_hours`, draw again from the next block. Nobody who has left can stall a merge.

**Verifier draw:** take the id of block `submit_height + verifier_delay_blocks` as a number. Sort eligible verifiers by login. The first verifier is at index `id mod n`. Further verifiers are the next indexes, wrapping around.

**Asks.** An `ASK` names one friend. Their `LEND` may reference it only before `expires`, and only for up to the asked `hours`. The ask code a friend runs is `<owner>/<repo>@<first 4+ hex of the ASK id>`. Their node confirms the `ASK` is signed by the person named in the prompt before it does anything. A lender working an ask only takes work in that goal.

**`any` resolves** to the open task whose `requires` the card meets, whose `depends_on` are all merged, and whose `estimate_hours` fits the claim's `budget_s`, with the lowest `priority`, then the lowest id.

**Bootstrap.** While a goal has fewer than 3 eligible verifiers:

- The founder's vouches don't count toward vouch chains.
- Rank 0 is enough to verify.
- An open `LEND` isn't required to be drawn as a verifier.
- An approving GitHub review from the founder or a lead counts as one verifier on a protected task.

The goal leaves bootstrap for good once it reaches 3 eligible verifiers.

## D-006 · The sandbox

- Inside the sandbox: the repo checkout, the task file, and the AI tool's own login. That login is the only credential allowed in.
- Never inside: SSH keys, GitHub tokens, the lender's home folder.
- Signing, pushing and posting to the inbox happen outside the sandbox, done by the node itself after the run.
- Network is off by default. A task can allowlist hosts, and the AI tool's own API host is always allowed.
