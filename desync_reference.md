# String-Comparison Desync — Quick Reference

**Meta-idea:** a bug appears whenever two layers compare "the same" string with
**different rules**. You supply a value that is *distinct* to the uniqueness /
registration check but *identical* to the target after the authorization layer
canonicalizes it. Live in the gap.

**Oracle warning (the 2-hour trap):** these grant privilege at the **authz
layer**. Your stored `role` will **not** change. Judge success *only* by the
protected endpoint returning `200`. Watching the `role` field makes a win look
like a loss.

---

## The desync classes

| # | Class | The gap you exploit | Example payload (`admin`) | Beats |
|---|-------|--------------------|---------------------------|-------|
| 1 | **Case-folding** | uniqueness is case-sensitive; authz does `LOWER()` / `ILIKE` | `Admin`, `ADMIN`, `AdmiN` | case-sensitive DB collation |
| 2 | **NFKC normalization** ★ | uniqueness compares raw bytes; authz NFKC-normalizes first | `admiｎ` (U+FF4E), `ａｄｍｉｎ` | raw uniqueness + normalizing authz |
| 3 | **Whitespace / control trim** | one layer strips, the other doesn't | `admin `, `admin\t`, `admin\n`, `admin\x00` | `.trim()` on one side only |
| 4 | **Length truncation** | authz compares a column truncated to N chars | `adminX`, `admin`+padding | `VARCHAR(N)` silent truncation |
| 5 | **Non-normalizing homoglyph** | *doesn't* beat NFKC — beats blocklists & human review | `аdmіn` (Cyrillic а/і) | naive blocklists, visual audit |

★ = what solved this box.

---

## Why #2 and #5 are different tools

- **NFKC lookalikes (fullwidth `ｎ`)** — chosen *because* they collapse to ASCII.
  They **match** an NFKC-normalizing authz layer. Right tool when the server
  normalizes.
- **Cyrillic homoglyphs (`а` U+0430)** — chosen *because* they **don't**
  normalize. They stay visually identical but never equal `admin` after NFKC.
  Right tool when the server has a blocklist / manual review but *no*
  normalization. Using one where the other is needed just fails silently.

---

## CyberChef gotcha

Typing keyboard `n` and escaping it gives `\u006e` — that's plain ASCII n.
`\uff4e` (`ｎ`) is a **different codepoint** that merely *looks* like n. Escaping
never hunts for lookalikes; it re-encodes what you give it. Generate the
lookalike first (`chr(ord('n')+0xFEE0)`), *then* escape to confirm.

```python
import unicodedata
c = "\uff4e"
unicodedata.name(c)                 # FULLWIDTH LATIN SMALL LETTER N
unicodedata.normalize("NFKC", c)    # 'n'   <- the whole exploit
```

Bulk fullwidth builder (ASCII U+0021..U+007E, offset +0xFEE0):

```python
def fw(s): return "".join(chr(ord(c)+0xFEE0) if "!"<=c<="~" else c for c in s)
fw("admin")   # ａｄｍｉｎ
```

---

## Enumeration order (one change per test)

1. `admin` exact — baseline; the `409` confirms the account exists.
2. case variants
3. whitespace / control padding
4. **NFKC single-char swap** (smaller blast radius than full-word)
5. NFKC full-word fullwidth
6. length truncation
7. homoglyph last

Single-char before full-word every time — fewer input filters tripped, cleaner
to explain on camera.
