# TextHitOffsetReceipt

[配布ZIPをダウンロード](./TextHitOffsetReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


An offline diagnostic and bounded repair planner for Java AWT `TextHitInfo` logical text positions. Compare character-side identity, insertion-gap equality, and exact widened coordinate arithmetic before replacing a caret-conversion operation or using a hit as a map key.

## Why this exists

`trailing(1)` and `leading(2)` have the same insertion point 2 but are different hits. `beforeOffset(2)` is the former, not `trailing(2)`. Hash codes represent the character index, so `leading(2)` and `trailing(2)` share a hash without being equal. Native insertion indexes are signed int values; the trailing hit at MAX wraps to MIN, and an opposite-side hit can preserve the native insertion index while changing the exact mathematical gap by 2^32. Java accepts the synthetic indices regardless of any document length. Combining equality by insertion offset, hit identity, and a foreign layout origin without deciding which observation matters can silently shift an insertion or merge distinct hit keys.

The standard API supplies the operations and queries; it does not compare two sequences of decisions and find a minimum permitted change under mixed intermediate observations. Existing font/ligature, segmentation, and attribute-range tools solve different problems; this tool does not modify fonts or text. The distinct contribution is an offline trace, exact gap/window classification, a finite search, and replayable native evidence.

## Quick start

Python 3 stdlib, local OpenJDK 21.0.13.1 on Linux, no packages, network, display, fonts, or actual text needed. The runtime gate checks Linux and the exact reported Java version; verification used OpenJDK 21.0.13.1 Debian and Python 3.12.16. Other builds reporting that version are still compared against the model; this is not a platform certification. Use a new output directory.

```sh
python3 -B text_hit_offset.py plan examples/01-before-offset-not-trailing-index.json --out receipt.json --export replay
python3 -B text_hit_offset.py check examples/01-before-offset-not-trailing-index.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir actual
cmp replay/Main.final actual/Main.final
cmp replay/Main.evidence.json actual/Main.evidence.json
```

See 日本語（配布ZIP内: README.ja.md）, validation（配布ZIP内: VALIDATION.md）, [MIT license](LICENSE), `examples/`, and prepared `walkthrough/`. Inputs and outputs are JSON; `Main.final` is an ASCII canonical JSON record followed by LF, not a document. The output record is computed from native observations, with derived diagnostics and exact bytes in the receipt. Exit 0 match/repair, 3 HOLD, 2 invalid input/output conflict. No existing output is overwritten. HOLD has no selected recipe/export.

## Contract

Version 1 contains `fixtures` (1–4 fixed windows), `steps` (1–8 operations, each an `old` policy and 1–5 unique `choices`, choice 0 is proposed), and `views` (1–60 observation targets). A window has `length` 0–32, nonnegative signed-int `base`, `hit` and `peer` arrays [signed int character index, 0 trailing or 1 leading]. They are synthetic logical indices only; no text or layout object is created. The window length is a count of abstract positions; do not infer grapheme boundaries. A view has id, fixture, stage (0 initial), metric (trace field or state for full row), target (old, candidate, soft). At least one hard old/candidate view. Old keeps the original value, candidate protects the proposed baseline value, soft participates in tie cost.

Operations (each `{"op":"...", "args":[...]}`):
- `leading`, `trailing`, `before`, `after` (signed int): actual static factories; the first pair uses charIndex and the second insertion offset.
- `other`, `canonical_before`, `canonical_after` (no args): actual opposite/factory using current native insertion index. `shift` (signed int): actual getOffsetHit; `shift_checked` is a wrapper that rejects invalid source or target, instead of clamping/wrapping invalid absolute/local coordinates.
- `peer` (index, side), `peer_other`, `peer_shift` (delta), `swap`, `copy` modify the modeled pair.
- `rebase` (new base) moves the logical window origin without moving either hit; `rebase_keep` adjusts the active hit using its exact insertion coordinate and retains bias, rejecting an invalid starting/target local gap. Peer deliberately remains local and its absolute coordinate may change. These are tool-local wrapper policies, not TextHitInfo or editor operations.
- `length` (0–32) changes the synthetic window only. `equals_hit` uses native equality, `equals_insertion` native insertion index comparison, `eq_exact` widened mathematical comparison. `noop`, `restart` (new epoch, original fixture). Known wrapper guard is a replayable observation; require status/validity views to enforce the contract.

Each step records actual index/leading/insertion/hash in `hit`, `peer`, both opposite and double-opposite hits, offsets for MIN/-1/0/1/MAX, typed/object equals and null equals, native HashMap key counts using hits vs native indices. `hit_exact_insertion` is mathematical charIndex + (trailing?1:0), `hit_absolute` is base + exact gap with no int truncation. `hit_valid` means logical local gap is in 0..length: character, start_sentinel (trailing -1), end_sentinel (leading length), or outside; `hit_char_inside` excludes both sentinel forms, including empty window. `hit_absolute_valid` also requires 0..MAX. Native wrap and exact gaps, equality, key collisions, and state transitions are diagnosed separately. `same_native_diff_hit` is native equal insertion but different hit; `native_wrap_alias` further identifies unequal exact gaps. `other_exact_preserved` can be false at the int edge even while `other_native_preserved` is true. A `guard` never changes state. Diagnostic data does not prove an index corresponds to a real text boundary.

The planner checks only user-listed choices. It selects lexicographic minimum (edited step sites, number of changed observations from choice-0 baseline, choice-index vector); it evaluates the complete first feasible edit depth, with max evaluation cap 10,000. A cap before completing that depth, any observed model/native discrepancy, or infeasibility returns HOLD. It does not infer unspecified edits, general Unicode, bidi visual order, caret strength, text length from content, layout hit-test geometry, IME, document positions, concurrency, editor safety, or rendering/font behavior. Both native narrowing and wrapper checks are deliberately diagnosed; the wrap is actual JDK observation, not a recommendation to use it. No source is copied from JDK.

## Primary references

- [Java SE 21 TextHitInfo](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/font/TextHitInfo.html): hit/index/bias, factories, equality, hash, opposite and offset.
- [Java SE 21 TextLayout](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/font/TextLayout.html): logical hit use in layout (not exercised here).
- [JLS 21 §4.2.2](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.2.2): integral operations and overflow.
- [Java SE 21 HashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html): map key semantics; no iteration order relied on.
