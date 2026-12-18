# Agents

## Coding conventions

See [coding-conventions.md](coding-conventions.md).

## Branch protection

Never disable, weaken, remove or otherwise change branch protection or repository
rulesets without Daniel's explicit, separate authorization naming the repository and
intended change. A rejected push never authorizes changing these protections. Use
the normal development branch and pull request workflow.
All changes to `main`, including post-release documentation, go through a pull request.

## Releases

Follow [Cutting a release](workflows.md#cutting-a-release). An annotated version tag is permanent
from its first push, even in draft. Never move, delete, recreate or reuse it. Never edit or delete
a published release or its files.

## Commit messages

Commit messages should be concise. Use a short imperative subject by default.
Add a body only for non-obvious design decisions, migrations, or rule semantics.
Do not include routine test results or PR-style summaries in commit bodies.

## Comments

- **Keep:** decisions, trade-offs, spec references (e.g. `PGN spec §8.2.5`, `FIDE 9.6.2`), subtle invariants, counter-intuitive behaviour.
- **Drop:** restating the code, narration of implementation steps, double-bookkeeping of test intent, and especially **filesystem paths or other physically-mirrored facts in prose** — those duplicate information the code already carries and silently rot when the code is reorganised.

No fixed line-count rule; a longer comment is fine when the content is genuinely irreplaceable. Rule of thumb: if an AI could regenerate the comment from the code, the comment is a maintenance liability.

## Testing

Verify changes with the **default** Maven profile: `mvn -o -q test` (and `mvn -o -q test-compile` for a quick compile check). It is fast because `RestrictTestConstants` shrinks the heavy exhaustive suites.

Do **not** run `mvn -Pfull test` for routine work — reserve it for **release sign-offs**. The full profile un-restricts three deliberately-exhaustive tests (`TestSanValidateFormatFailureOracleComplement` ~75s, `TestFenRoundtripPgn` ~36s, `TestLegalMovesAgainstCreatedUsingValidation` ~33s) and runs ~3 min sequentially, which is impractical for iteration. The default profile already covers the fast path.
