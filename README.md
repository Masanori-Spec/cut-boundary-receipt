# CutBoundaryReceipt 1.0

[配布ZIPをダウンロード](./CutBoundaryReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Check a GNU cut pipeline migration before projected records lose columns, empty fields, delimiters, encoding bytes, or framing.** A new field flag can silently discard a delimiter-free summary row; a range refactor that appears equivalent can insert different separator bytes. A character request on GNU cut 9.7 can actually cut through UTF-8. This offline CLI compares finite pipelines, selects the smallest permitted changes preserving declared observations, and refuses to export if its model and real cut disagree.

日本語（配布ZIP内: `README.ja.md`） · Sources and validation（配布ZIP内: `VALIDATION.md`） · [MIT](LICENSE)

## Runtime gate: GNU coreutils 9.7 only

Python 3.10+ intended; CPython 3.12.16 verified, with an existing GNU `cut (GNU coreutils) 9.7` and `locale` utility. **The native version and locale probes must match exactly**: C charmap ANSI_X3.4-1968 and C.utf8 charmap UTF-8. This is a pinned simulator, not a portable assertion about BSD cut, BusyBox, uutils, or newer GNU versions. Newer GNU coreutils can have true character-aware behavior. Do not downgrade or install software just to run this; use a trusted existing matching environment or review the examples. No account, network, paid API or dependencies other than Python and existing system utilities. Native subprocesses receive only enumerated flags and supplied bytes over stdin, no shell, user-supplied path, or external file.

## Try

Extract the entire ZIP. In that project's directory:
```sh
python3 -B cut_boundary.py plan examples/01-pass-through-undelimited.json --out receipt.json --export replay
python3 -B cut_boundary.py check examples/01-pass-through-undelimited.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir actual-bins > actual.json
cmp actual.json replay/trace.json
cmp actual-bins/Main.bin replay/Main.bin
```
Use new output names for every run; existing paths are not overwritten. Actual-bins is produced by the standalone re-execution using the native system tool, not copied from the planner output.

Example: input A:1 LF, summary LF, B:2 LF. Old field 2, colon delimiter, normal behavior emits 1 LF, summary LF, 2 LF. Adding only-delimited suppresses summary. The contract selects one edit to restore old exact bytes. The 38 synthetic examples and expected statuses are indexed in examples/index.json. Walkthrough includes the actual receipt and output. It also includes a hold receipt illustrating a discovered native discrepancy.

## A real discrepancy (kept as a hold)

With GNU cut 9.7, C locale, bytes input `a:` with **no final NUL**, field separator colon, `-z -f2`, the expected ordinary record-framing model emits one NUL (hex 00, empty second field). The installed native command instead emits **zero bytes**. With `-z -s -f1`, it emits 61 (a), not 6100. This is not silently "corrected", generalized to unrelated cases, or accepted as equivalent. The model and actual byte sequences are recorded in a native_mismatch stage; subsequent phases are blocked and the plan is hold_native with no selected recipe or binaries. Other 9.7 cases with missing terminator and trailing field delimiter show similar outcomes. See examples/native discrepancy cases and verification/matrix.json for observed witnesses. Fully terminated input can avoid this particular edge, but check your exact scenarios before use.

## Contract format

Exactly version (integer 1), steps, fixtures, views. Example:
```json
{
  "version":1,
  "steps":[{"old":{"mode":"fields","list":"2","delimiter":"3a","output_delimiter":null,"only_delimited":false,"complement":false,"zero":false,"locale":"C"},
    "choices":[{"mode":"fields","list":"2","delimiter":"3a","output_delimiter":null,"only_delimited":true,"complement":false,"zero":false,"locale":"C"},
               {"mode":"fields","list":"2","delimiter":"3a","output_delimiter":null,"only_delimited":false,"complement":false,"zero":false,"locale":"C"}]}],
  "fixtures":{"Main":{"input_hex":"413a310a73756d6d6172790a423a320a","probes":["0a","00","3a"]}},
  "views":[{"id":"keep","fixture":"Main","stage":1,"metric":"output_hex","target":"old"}]
}
```

- steps: 1–48 entries, old and choices only, each policy contains the eight fields shown above. Choices 1–5 distinct; first is initial candidate, old not added automatically. Stage output bytes are stdin of next stage. A change of zero mode can reinterpret earlier output framing.
- fixtures: 1–6 named scenarios, each exactly input_hex and probes. Lowercase even-length hex bytes only, initial max 512 bytes (empty allowed). probes: 0–16 distinct nonempty byte strings represented as lowercase hex, each 1–8 bytes. No file-reading path or shell pipeline supplied.
- Fixture/view IDs start with ASCII letter, followed by up to 31 ASCII letters, digits, underscores or hyphens. Whole UTF-8 JSON max 6,000,000 bytes. Unknown or duplicate JSON object fields, unsupported policy, invalid ranges/hex, nonfinite numbers rejected.

### Policy (fixed argv only)

| Field | allowed and behavior |
|---|---|
| mode | fields (-f), bytes (-b), characters (-c); for pinned 9.7 both byte/character modes select bytes under both supported locales |
| list | comma-separated positive ranges N, N-M, -M, N-; explicit numbers 1–128, open tail continues to record end; 1–24 ranges, ≤160 characters, no whitespace/leading zero |
| delimiter | fields only: one ASCII byte represented by 2 lowercase hex chars (09 TAB, 3a colon, 00 NUL); null in bytes/characters |
| output_delimiter | null = default; 1–8 bytes as hex; 00 means GNU empty option argument producing one NUL, **not an empty separator**; other values may not contain NUL |
| only_delimited | bool; true only in fields mode, suppress records without delimiter |
| complement | bool; invert range selection |
| zero | bool; true record terminator NUL, false LF |
| locale | C or C.utf8; native environment explicitly set; charmap checked |

Field delimiter equal to record terminator is excluded (e.g. NUL delimiter with zero=true), arbitrary multibyte field delimiters excluded. LF as field delimiter is allowed in zero mode, NUL as field delimiter in LF mode. A hex delimiter 00 is passed as a deliberately empty option value, since embedded NUL cannot be part of an argv element. The same applies to output_delimiter 00. Null output_delimiter is default (input delimiter in field mode; no inserted separator in byte mode). Limit flags to these options; no raw command fragments, alternate input paths, -n or other utilities.

- Selection positions are one-based and emitted in original order, not order of list entries. Overlap/duplicate indices included once.
- Byte/character mode with explicit output delimiter inserts separators between nonoverlapping declared **ranges**, including adjacent ranges: list 1,2 produces a|b; list 1-2 produces ab with separator |. Intersecting ranges merge; complement uses remaining contiguous gaps. Clipped/out-of-range selections do not create empty ranges.
- Field mode joins selected existing fields with selected/default delimiter, preserves empty fields, and never fabricates missing field values. A delimited record whose selected fields don't exist still gets empty terminated projected output under ordinary model. A record with no field delimiter passes through verbatim (with terminator) or is suppressed; it does not go through field projection even with a high field selection/complement.
- The model processes record bodies and preserves one terminator for each emitted record, even final unterminated body. Native behavior is checked against this model for every stage; the special native discrepancies described above produce hold, rather than an inferred convention. Empty input has no records.
- No CSV quotes/escapes, grapheme clusters or text decoding used in projection; raw byte semantics. valid_utf8 is diagnostic only. Invalid UTF-8 input/output is permitted in the bounded binary experiment, not a recommendation to pass it to text consumers.

### Trace and views

Stage 0 = input, n = after step n. State includes status initial/ok/limit/unsupported_runtime/native_mismatch/blocked, output_hex, size in bytes, valid_utf8 (strict decoding), lf_count, nul_count, counts (non-overlapping probe bytes), records (model's per-input record provenance and projected output, validated in concatenation against real cut), mismatch. Each record has input_hex excluding terminator, disposition projected/passthrough/suppressed, selected (one-based field indices or byte range endpoints; null on pass-through/suppress), output_record_hex excluding model-appended terminator (null if suppressed). An output separator may itself contain LF/NUL, so source-row evidence isn't a guarantee of physical output record count; lf_count/nul_count are physical byte counts. Input record body not retained on limit/mismatch except modeled and actual full mismatch hex; later blocked stages have no output. This data may include all original bytes, so use synthetic/non-sensitive fixtures only.

views: 1–60 entries, unique id, at least one hard. Each exactly id, fixture, stage, metric, target, plus probe for metric count. Metric state = entire stage; otherwise output_hex, size, valid_utf8, lf_count, nul_count, counts, records, status, or count (requires a probe already declared in fixture). target old keeps old observation; candidate keeps initial candidate; soft affects tie-break only. Exact comparisons, not textual/Unicode equivalence. Use exact output_hex for byte-for-byte preservation; a count-only or valid_utf8 target can allow different bytes. Explicit native mismatch and unsupported runtime are always held, regardless of hard views.

Intermediate output maximum 2,048 bytes per stage. The restricted input and delimiter lengths bound a single native call; the result can exceed 2,048 before rejection, but no further stage runs on oversized bytes. Limit stage null output, next blocked. Old/candidate reference limit yields hold_reference_limit; other oversized vectors cannot be chosen.

## Search / receipts

For each evaluated vector in each fixture, the CLI independently models each stage and executes actual GNU cut on stdin; compares full output bytes before accepting model provenance. If **any evaluated** native/model discrepancy, runtime mismatch or native command failure occurs (even if a different choice at the same depth already looked feasible), hold_native; no partial selection/binaries. Nonmatching vectors are not treated as ordinary infeasible observations. The planner first runs old and initial candidate. It evaluates zero edits and then increasing number of changed step sites, finishing the whole first feasible depth. Rank: edited step count, number of declared observations differing from current candidate (hard+soft), lexicographic full choice-index vector. The proof is restricted to permitted policies and declared traces; not a proof of arbitrary cut behavior. --cap 1..10,000 candidate vectors (choice zero counts, old does not); unfinished depth yields hold_cap, full exhaustion hold_infeasible. Nominal choices are not materialized. Each native call has a four-second timeout; the search cap is not a total timeout.

Exit 0 match/repair, 3 hold_native/hold_cap/hold_infeasible/hold_reference_limit, 2 invalid input/I/O/oversized receipt/check disagreement. Receipt includes canonical contract hash, actual runtime/locale profile, old and candidate evidence, full observations, counts, and if certified selected steps/traces/observations/edits/score. Check recomputes full receipt with same cap/runtime (valid holds can verify). This is reproducibility, not a digital signature.

--export (success only) writes replay.py, recipe.json, trace.json, observations.json, plus one raw final `<fixture>.bin`. Standalone replay --out-dir (new directory only) likewise emits binaries only when every stage checks. On hold, no final binary, no proposed recipe. No external activity or real file modifications. Receipts include input payloads; do not place private data in shareable contracts.

## Scope and tests

Pinned 9.7 profile only; finite binary/text data, ASCII field delimiters, bounded ranges/options. No CSV quoting, character-aware future version emulation, locale inference, arbitrary shell, filesystem source transformation, or proof beyond tested conditions. No novelty/demand/performance claim. Primary references and actual discrepancy coverage: VALIDATION.md.

```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
sha256sum -c SHA256SUMS
```
