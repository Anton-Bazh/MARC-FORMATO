# The `.marc` format — specification

**Format version: `1.2.0`** · Status: stable · License: [CC BY 4.0](LICENSE-SPEC)

`.marc` is the portable file format of [MARC](README.md): a complete Markdown wiki (pages, images, attachments and a small manifest) in a single file. It is an **open format**: anyone can read, create and modify `.marc` files with their own tools, without MARC. Every MARC edition (EN, E and M) follows this same specification, so a `.marc` created in one opens in the others.

The key words **must**, **must not** and **should** are used as in RFC 2119. Field names in `manifest.json` are part of the format and are kept in Spanish (`version_formato`, `nombre_proyecto`…); they must not be translated.

## 1. A ZIP file

A `.marc` is a **standard ZIP archive** with a different extension.

- Rename `.marc` to `.zip` and any archive tool opens it; no special software is needed.
- Compression is **lossless**: no file changes and no image loses quality.
- Large files are supported (ZIP64).

## 2. Structure

```text
my-wiki.marc
├── manifest.json      the package manifest; always the FIRST entry of the ZIP
├── content/           the Markdown files (.md, .markdown)
└── assets/            everything else (images, PDF, data…)
```

Nothing else is allowed at the root.

### Mirrored trees

`content/` and `assets/` use **the same relative paths** as the original folder. When the package is opened, both trees are **overlaid** into a single folder, so the links inside your documents keep working **without rewriting the Markdown**: every `.md` is byte-for-byte identical to the original.

```mermaid
flowchart LR
    subgraph O["Original folder"]
        A["Architecture/doc.md"]
        B["Architecture/diagram.png"]
    end
    subgraph P["Inside the .marc"]
        C["content/Architecture/doc.md"]
        D["assets/Architecture/diagram.png"]
    end
    subgraph R["When opened"]
        E["Architecture/doc.md"]
        F["Architecture/diagram.png"]
    end
    A --> C --> E
    B --> D --> F
```

The same path must not exist in both trees.

## 3. `manifest.json`

A UTF-8 JSON object:

| Field | Type | Rule |
|---|---|---|
| `version_formato` | string (`"1.2.0"`) | Version of this specification. A reader accepts any `1.x.x` and rejects any other major version |
| `nombre_proyecto` | string, not empty | Name of the wiki |
| `tipo_origen` | `"git"` or `"local"` | Where the content came from |
| `repositorio_url` | string or `null` | Required with `git` (without user or password); `null` with `local` |
| `rama` | string or `null` | Branch. Required with `git`; `null` with `local` |
| `ultimo_commit` | string or `null` | Packaged commit (with `git`); `null` with `local` |
| `fecha_empaquetado` | string, ISO 8601 date in UTC (`2026-10-06T12:00:00Z`) | Updated every time the package is rewritten |

Example, **local** origin:

```json
{
  "version_formato": "1.2.0",
  "nombre_proyecto": "My wiki",
  "tipo_origen": "local",
  "repositorio_url": null,
  "rama": null,
  "ultimo_commit": null,
  "fecha_empaquetado": "2026-10-06T12:00:00Z"
}
```

Example, **git** origin:

```json
{
  "version_formato": "1.2.0",
  "nombre_proyecto": "MARC-DOC",
  "tipo_origen": "git",
  "repositorio_url": "https://github.com/Anton-Bazh/MARC-DOC.git",
  "rama": "main",
  "ultimo_commit": "4d7cabb…",
  "fecha_empaquetado": "2026-10-06T12:00:00Z"
}
```

> [!CAUTION]
> **Never credentials.** No field may contain tokens (`ghp_…`, `github_pat_…`), private keys (`-----BEGIN … PRIVATE KEY-----`) or `Bearer …` headers. A `.marc` that contains them **is not valid**: MARC refuses to create or open it. Tokens are kept separately, in each system's secure store.

## 4. Rules for writing a `.marc`

| Rule | Detail |
|---|---|
| Order | `manifest.json` must be the **first** entry of the ZIP |
| Markdown | `.md` and `.markdown` files go in `content/`; everything else in `assets/`, with the same relative path |
| Paths | Relative, with `/` as separator, without `..` or absolute paths |
| Always excluded | **Hidden** files and folders (starting with `.`: `.git`, `.obsidian`, `.env`…, which may hold credentials), except `.marc-notas/` as described below; **symbolic links** and **other `.marc` files** |
| Compression | DEFLATE for everything **except** already-compressed formats, which are stored without recompression (method *stored*) so their bytes stay identical: `png jpg jpeg gif webp avif heic jxl pdf zip gz xz bz2 7z zst mp4 mov webm mkv mp3 ogg opus m4a flac woff woff2 docx xlsx pptx odt ods odp` |

> [!NOTE]
> *Stored* compression is a recommendation. A reader must accept any standard ZIP method; storing the formats above only avoids spending time without saving space.

### Team notes

The hidden `.marc-notas/` directory at the wiki root is the only exception to the hidden-file exclusion. Writers include its files under `assets/.marc-notas/`, preserving their relative paths. Readers overlay those entries back into `.marc-notas/` when opening the package. Other hidden files and directories remain excluded.

## 5. Rules for reading a `.marc`

A reader must **validate the whole package before extracting a single file**, and reject it if:

| Case | Why |
|---|---|
| `manifest.json` is missing, is not valid JSON, or its `version_formato` has another major version | The package cannot be interpreted |
| It contains credentials (§3) | Security |
| A path contains `..`, is absolute or starts with a drive (`C:`) | Prevents writing outside the destination folder (*zip slip*) |
| It contains symbolic links | They could point outside the package |
| There are entries outside `manifest.json`, `content/` and `assets/`, duplicate paths, or the same path in both trees | Invalid structure |
| More than **200 000** entries, more than **64 GiB** uncompressed, or an entry larger than 1 MiB that decompresses more than **200 times** its size | Protection against decompression bombs |

Recommendation: extract into a temporary folder and rename it at the end, so a half-written tree is never left behind.

## 6. Format versions

`version_formato` follows **major.minor.patch**:

- **Minor and patch:** compatible changes (new optional fields, clarifications, the `.marc-notas/` writer exception in 1.1.0, and the optional signature and encryption layers of §9 and §10 in 1.2.0). A `1.x` reader accepts them.
- **Major:** incompatible changes. A reader must reject, with a clear message, a package of another major version.

The format version is **independent** of the version of the MARC editions.

## 7. Using it

### Create a `.marc` with system tools (Linux)

From your wiki folder, with `zip` and `jq` installed:

```bash
SRC="$PWD"; OUT="$HOME/my-wiki.marc"; TMP=$(mktemp -d)
mkdir -p "$TMP/content" "$TMP/assets"
# Markdown to content/, everything else to assets/ (excluding hidden files except .marc-notas/, and symbolic links)
find . -type f ! -path '*/.*' ! -iname '*.marc' -print0 | while IFS= read -r -d '' f; do
  case "${f,,}" in *.md|*.markdown) d="content" ;; *) d="assets" ;; esac
  mkdir -p "$TMP/$d/$(dirname "$f")" && cp "$f" "$TMP/$d/$f"
done
if [[ -d .marc-notas && ! -L .marc-notas ]]; then
  find .marc-notas -type f ! -path '*/.*' ! -iname '*.marc' -print0 | while IFS= read -r -d '' f; do
    mkdir -p "$TMP/assets/$(dirname "$f")" && cp "$f" "$TMP/assets/$f"
  done
fi
jq -n --arg n "$(basename "$SRC")" --arg f "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  '{version_formato:"1.2.0", nombre_proyecto:$n, tipo_origen:"local",
    repositorio_url:null, rama:null, ultimo_commit:null, fecha_empaquetado:$f}' > "$TMP/manifest.json"
cd "$TMP" && rm -f "$OUT" && zip -q -X "$OUT" manifest.json && zip -q -X -r "$OUT" content assets
rm -rf "$TMP"
```

The version 1.0 reference writer omits team notes. Its reader can extract them. To create a version 1.0 package, use `python3 reference/marc.py pack my-folder my-wiki.marc`.

### Read a `.marc` from a program (Python)

Standard library only:

```python
import json, zipfile

with zipfile.ZipFile("my-wiki.marc") as z:
    manifest = json.loads(z.read("manifest.json"))
    pages = [n for n in z.namelist() if n.startswith("content/") and not n.endswith("/")]
    print(manifest["nombre_proyecto"], "·", len(pages), "pages")
    home = z.read(pages[0]).decode("utf-8")
```

> [!WARNING]
> If you are going to **extract** a `.marc` you did not create, apply the checks of §5 first (the reference implementation does: `python3 reference/marc.py extract`). Reading the content in memory, as above, is safe; writing it to disk without validating the paths is not.

## 8. Behaviour of the MARC applications (informative)

This section describes how MARC uses the format; it adds no rules.

| Behaviour | Detail |
|---|---|
| Editing | In MARC E and M every `.marc` is editable: each save rewrites the package (with an updated `fecha_empaquetado`), atomically |
| Linking (`git` origin) | A `.marc` with `tipo_origen: "git"` can be **linked** with its repository: MARC clones it, places it at `ultimo_commit`, keeps what was edited inside the `.marc` as a draft and then brings in newer commits. After publishing or updating, the package is rewritten with the new `ultimo_commit` |
| History | Git history is **not** stored inside the package (it would include other people's e-mail addresses and grow large); it comes from the link |
| MARC EN | The lightweight edition opens `git`-origin packages as read-only |

## 9. Signed packages

A `.marc` may carry an **Ed25519 signature** (RFC 8032) that proves which key produced it and that no byte changed since. The signature lives in the **ZIP comment** of the end-of-central-directory record, which ZIP readers ignore, so a signed package is still a valid `1.x` package and a reader without signature support opens it unchanged.

The comment is exactly 218 ASCII bytes:

```text
MARC-SIGNATURE-1 ed25519 <public key: 64 lowercase hex digits> <signature: 128 lowercase hex digits>
```

The signed message is the 18 bytes `marc-signature-v1` followed by a zero byte, then the 32-byte **BLAKE3** hash of every byte of the file that precedes the comment, including the comment-length field of the end-of-central-directory record. To sign, a writer takes an unsigned package (empty comment), sets the comment length to 218, hashes the file, signs and appends the comment.

A reader that verifies signatures:

- treats a package with an empty comment as **unsigned**;
- must reject a package whose comment is not empty and is not a signature that verifies (any other comment, a malformed one, or a signature that does not match), so that changing any byte of a signed package makes it fail;
- should use strict verification (reject non-canonical encodings and small-order keys).

A signature proves which key signed; whether that key is trusted is the receiver's decision. Removing the comment and resetting its length yields a valid unsigned package, which readers must present as unsigned.

## 10. Encrypted packages

An encrypted `.marc` is an **[age v1](https://age-encryption.org/v1) file** whose plaintext is a complete `.marc` (signed or not). It is recognized by its first line, `age-encryption.org/v1`. Nothing about the wiki is visible without the key: only the age header, which lists the recipient stanzas. A `1.x` reader without encryption support rejects it as "not a ZIP archive".

Two exclusive modes exist:

| Mode | Header | Opens with |
|---|---|---|
| Recipients | Standard age recipient stanzas. MARC writes post-quantum `mlkem768x25519` recipients (`age1pq1…`) and reads classic `X25519` too | The matching age identity; also the `age` tool (1.3 or later) |
| Password | A single `marc-argon2id` stanza | The password |

The `marc-argon2id` stanza is:

```text
-> marc-argon2id <salt: 32 lowercase hex digits> <memory in KiB> <passes> <lanes>
<base64 body, as for any age stanza>
```

Its body is the 16-byte age file key encrypted with **XChaCha20-Poly1305** under a 32-byte key derived with **Argon2id** (version 0x13) from the password, normalized to Unicode NFC and encoded in UTF-8, the 16-byte random salt and the stanza's parameters. The nonce is 24 zero bytes, which is safe because the salt, and so the key, is new for every file. Writers use 65 536 KiB, 3 passes and 1 lane. Readers must refuse more than 1 048 576 KiB, 16 passes or 8 lanes before deriving anything.

As with age's own `scrypt` stanza, a `marc-argon2id` stanza must be the only stanza of the header (age's random `*-grease` stanzas aside): a reader must reject a header that mixes it with any other recipient.

Readers should authenticate the whole payload before extracting and must never write the plaintext to disk outside the extracted wiki. Exports produced from an opened package (PDF, Word) are not encrypted.

## Changes

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-10-06 | First stable version |
| 1.1.0 | 2026-12-18 | Include `.marc-notas/` under `assets/` when writing packages |
| 1.2.0 | 2026-12-18 | Optional Ed25519 signature in the ZIP comment (§9) and age encryption by recipients or password (§10) |
