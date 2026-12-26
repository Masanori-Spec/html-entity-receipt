# HtmlEntityReceipt

[配布ZIPをダウンロード](./HtmlEntityReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A local migration workbench for Python **html.escape** and **html.unescape** plain-text transformations. Changing quote escaping, removing or adding a decoding pass, or replacing an entity spelling can alter bytes, Unicode positions, unknown-reference handling and the number of codepoints emitted. Preserve explicitly declared observations through a minimum permitted policy-change receipt.

This is **plain-text character-reference conversion, not an HTML parser, sanitizer, DOM operation or security validator**. Output may contain angle brackets, quotes, controls or text that means something in another context. It remains inert data here; never treat a passing receipt as evidence of safe browser insertion or execute output.

Examples on CPython 3.12.16:
- `&amp;amp;` decodes once to `&amp;`, twice to `&`.
- `&notit;` produces ¬it; by a legacy named prefix, whereas `&notin;` produces ∉.
- `&#x80;` produces €, `&#129;` retains U+0081 control. `&#0;`, surrogate references and out-of-range numbers produce U+FFFD; several disallowed controls/noncharacters are removed by Python's API implementation. `&NotEqualTilde;` yields two codepoints.
- Escaping with quote true changes both quotation marks; quote false leaves them alone. Multiple escaping passes are visible and not assumed idempotent.

## Run offline

Requirements: CPython 3.12, exact HTML5 entity-table digest and matching semantic probes (verified 3.12.16). Standard library only. No browser, HTML rendering, network, accounts, external service, arbitrary code or paid dependency. Unzip.

```sh
python3 -B html_entity.py plan examples/01-one-vs-two-unescape.json --out receipt.json --export replay
python3 -B html_entity.py check examples/01-one-vs-two-unescape.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir rerun
```

Use fresh paths, no overwrite. Success exports standalone replay, recipe, trace, observations, exact final UTF-8 bytes (.rendered, no added LF), and .entities.json pass/token provenance. This is text data, not an HTML file. A HOLD has evidence but no accepted export. Plan/replay exit 0 certified, 3 HOLD, 2 input/I/O error. Check verifies recomputed entire receipt, including a correct HOLD. Shared diagnostic exit_code/stderr_hex fields are app status/diagnostic representation, not subprocess status.

## Contract v1

- 1–48 independent sites, old and 1–5 distinct choices, choice 0 initial candidate; stage 0 empty. Each site reads selected original fixture text independently. Within one policy, up to three conversions execute in sequence on the previous pass's **text**, never executing its content.
- Policy text A/B/C/S/O and operations list of length 1–3, each one of unescape, escape_quote, escape_plain. Quote variants call html.escape(..., quote=True/False); unescape calls html.unescape. No arbitrary functions, DOM context or configurable expression.
- 1–6 named fixtures; exactly five text slots, each Unicode scalar string <=256 codepoints, total raw UTF-8 bytes across slots <=4096, surrogate codepoints rejected. Literal NUL, Unicode controls, whitespace, combining marks and astral characters are allowed and accounted for. Probes <=16 unique nonempty lowercase hex byte strings (1–8 bytes).
- Views: 1–60 objects with id, fixture, stage, metric, target old/candidate/soft. At least one hard view; metric count additionally specifies a declared probe (non-overlapping byte occurrences). Metrics: state/status/output_hex/size/valid_utf8/lf_count/nul_count/counts/count, parts, passes, named_count, prefix_count, numeric_count, remapped_count, replacement_count, deleted_count, unknown_count, bare_amp_count, escaped_count, value_evidence, diagnostic, unsafe_hex. Counts across all passes, not unique references.
- Escape: independent scanner changes &, <, >; quote variant also double and single quote. An output entity is not recursively escaped in that pass. Unescape: recognize decimal digits or x/X hex digits after `&#` (optional semicolon). Malformed numeric reference with no digits is unchanged. Named candidate accepts up to 32 characters excluding tab/LF/form-feed/space/< /&/#/semicolon, then optional semicolon. A full case-sensitive name matches the runtime's html.entities.html5 table (includes semicolonless legacy keys); otherwise longest valid prefix of length >=2, preserving suffix. Unknown candidate left unchanged; unmatched ampersands in literal runs counted separately. This is CPython plain-text scanning, not HTML tokenizer context rules (e.g., equal sign following legacy prefix is still decoded).
- Numeric classification: replacement U+FFFD for zero, surrogate, out-of-range. C1 U+0080..U+009F follows Windows-1252 remapping, with undefined slots retained as original controls; remapped_count includes these retained C1 slots. Certain controls/noncharacters deleted (including U+0001..8, U+000B, U+000E..1F, U+007F, U+FDD0..FDEF and last two values per Unicode plane); CR remains CR. Other valid numeric references convert to Unicode scalar. Raw literal control characters are not cleaned by this API. This explicitly describes tested Python unescape behavior, not a claim that discarding noncharacters is an independent HTML parser rule.
- Each pass records input/output UTF-8 hex and ordered tokens. Token: kind literal/escape/named_exact/named_prefix/unknown_named/numeric_literal/numeric_remapped/numeric_replacement/numeric_deleted, original raw string, emitted text, numeric radix/value (decimal-string, when numeric), matched entity key and unconsumed suffix, semicolon flag of the entire candidate (not necessarily matched prefix), half-open codepoint and UTF-8 byte source/output spans. Deletion yields zero-width output span; multi-codepoint replacement expands output. Span points are relative to each pass, not a direct map from original to final.
- Full actual public html.escape/unescape called for each pass and separately for each token. Both actual complete pass and isolated token results compared with modeled text; independent test oracle also verifies scanner and all spans. Unsupported runtime/table digest or any mismatch causes HOLD, never silent acceptance. Successful identical policies may be cached within a fixture trace only, separate traces re-evaluated.
- Optimize lexicographically: number of changed sites vs candidate, number of all changed views, then choice-index vector. Every hard view equals declared old/candidate reference. Complete first successful depth before proof. Cap <=10,000 candidate vectors/default 10,000, HOLD if incomplete. Input and receipt JSON size cap 6 MB. Proof restricted to supplied fixtures/choices/observations.

## Tests and sources

```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
sha256sum -c SHA256SUMS
```

Primary references: [Python 3.12 html](https://docs.python.org/3.12/library/html.html), [html.entities](https://docs.python.org/3.12/library/html.entities.html), [CPython v3.12.16 Lib/html/__init__.py](https://github.com/python/cpython/blob/v3.12.16/Lib/html/__init__.py). The built-in module already offers conversion, and the public HTML5 name table supplies reference data. Our addition is independent scanning, byte/codepoint witness across bounded passes, and minimum-change verification. The table is used from installed standard library, not copied into the distribution; digest pins the tested table. The independent oracle uses separate regex scans and byte accounting, reference Unicode/Windows-1252 rules, Cartesian choice enumeration, and every public name table key was tested.

See VALIDATION.md and verification JSON for measured counts. All fixtures synthetic. No claim of HTML validity, HTML safety, sanitization, context-sensitive parsing, or security. MIT; reused MIT Receipt scaffold contributor notices retained. CPython is external, not bundled.
