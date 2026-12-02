<p align="center"><img src="docs/assets/banner.svg" alt="Stegora, a provenance mark that lives inside the pixels. Platanus Hack 26, Bogotá, team 12" width="100%"></p>

<p align="center">
  <img src="./project-logo.png" alt="Stegora logo" width="96" />
</p>

<p align="center">
  <b>Stegora</b> · team-12 · Platanus Hack 26: Bogotá · Track: 🛡️ AI Security<br>
  <a href="https://stegora.xyz/"><b>Live demo: stegora.xyz</b></a> ·
  <a href="https://github.com/platanus-hack/platanus-hack-26-co-team-12">Repository</a>
</p>

Stegora hides a provenance mark **inside the pixels**, not in the metadata. The
sender signs an image and gets back a visually identical file (PSNR 39.27 dB).
Later, even if the image arrives cropped, rescaled, recompressed or forwarded
through WhatsApp, the 16-byte identifier comes back exact. It is **a registry,
not a detector**: the answer is "identifier recovered" or "no readable mark",
never an accusation.

<p align="center">
  <img src="docs/assets/demo-landing.png" alt="Stegora landing page: the same image four times, the same code every time" width="100%">
</p>

## Why

Anyone can now fabricate a photo, an audio clip or a video that looks real. The
deeper problem is that you can no longer **prove where the authentic material
came from**.

Article 50 of the EU AI Act requires AI-generated content to be marked. The main
way to comply, C2PA / Content Credentials, writes that mark into the
**metadata**, a label stuck on the outside of the file. Metadata is stripped on
the first re-share (a social-network upload, a WhatsApp message). The file keeps
circulating; its provenance does not.

Stegora puts the mark inside the content itself, in the DCT coefficients that a
lossy compressor has to keep for the picture to still look like the picture.

The product is two gestures:

- **Sign.** The sender uploads an image and types a name, optionally a title and
  a link. They get the marked file back and an entry is written to the registry.
- **Verify.** Anyone uploads an image, **with no password**, and gets that entry
  back (who signed it, when, under what title) or "no readable mark".

The demo adds an attack bench: it crops, rescales, recompresses and runs the
WhatsApp channel over the image you just signed, and shows what survives each
one.

<p align="center">
  <img src="docs/assets/demo-sign.png" alt="Sign tab: the image is marked, gets a 16-byte code and a registry entry" width="49%">
  <img src="docs/assets/demo-attacks.png" alt="Tests tab: after a large crop plus the WhatsApp channel the identifier is recovered exactly" width="49%">
</p>
<p align="center"><sub>Left: signing an image. Right: the same image after a large crop plus the WhatsApp channel, identifier recovered exactly. Screenshots of the demo UI (in Spanish) running locally against the real codec.</sub></p>

## How it works

The identifier is not written *on top of* the image; it is spread through it.

1. **Prepare the message.** The 16 random bytes are compressed with zlib,
   encrypted with ChaCha20-Poly1305 and padded with Reed–Solomon redundancy, the
   same trick that keeps a scratched CD playing.
2. **Hide it in the frequencies.** Instead of touching single pixels, QIM nudges
   8×8 DCT coefficients, the structures JPEG and WhatsApp must preserve.
3. **Tile it.** The full payload repeats in a 128 px tile across the whole image,
   plus an additive sync template, so a crop takes some copies but never all.
4. **Extract blind.** Verification needs no original, no metadata and no sidecar
   file, only the key. The AEAD tag is the only acceptance criterion: the
   identifier comes back exact or not at all.

```mermaid
flowchart LR
    A["Sender uploads image<br/>+ name, title, link"] --> B["Random 16-byte ID"]
    B --> C["zlib → ChaCha20-Poly1305<br/>→ Reed–Solomon(84,44)"]
    C --> D["QIM on 8×8 DCT<br/>128 px tile + sync template"]
    D --> E[("Registry entry<br/>ID → who, when, title")]
    D --> F["Marked image"]
    F --> G["Shared / attacked<br/>crop · rescale · JPEG · WhatsApp"]
    G --> H["Blind extraction<br/>sync search → soft decode → RS"]
    H --> I{"AEAD tag valid?"}
    I -- no --> J["No readable mark"]
    I -- yes --> K{"ID in registry?"}
    E -.-> K
    K -- yes --> L["Provenance verified<br/>who signed it and when"]
    K -- no --> M["Valid code, no registry entry"]
```

Keys come from a passphrase through Argon2id → HKDF, split into `k_cipher` (per
tenant) and `k_chaos` (shared), so a verifier checks N clients with a single sync
search and no client can read or forge another's marks. Verification is a server
call because ChaCha20-Poly1305 is symmetric: whoever can verify can also forge,
so the registry key never leaves the server. The payload is 16 **random** bytes,
never personal data.

Full technical detail (Argon2id, ChaCha20-Poly1305, Reed–Solomon, QIM on DCT,
fixed-point logistic map for the layout) is in
[docs/arquitectura.md](docs/arquitectura.md).

## Robustness

Demo profile, 3 real photographs × 10 signatures = **30 attempts per attack**.
Each row counts **exact recovery of the 16-byte identifier**, not a percentage of
correct bits. Source: [`web/tasas.json`](web/tasas.json), regenerated with
`web/tasas.py`.

| Channel attack | Exact recovery |
|---|---|
| Clean image | 100 % (30/30) |
| JPEG Q75 | 100 % (30/30) |
| Crop to 800 px | 100 % (30/30) |
| Crop to 400 px | 97 % (29/30) |
| Crop to 256 px | 97 % (29/30) |
| Rescale ×0.75 | 100 % (30/30) |
| WhatsApp (1600 px, Q75) | 100 % (30/30) |
| Crop + WhatsApp | 100 % (30/30) |

Mean PSNR of the marked images: **39.27 dB**. False positives with a wrong
passphrase: **0**.

### Declared limits

They weigh as much as the successes, which is why they are in the interface and
not in a footnote:

- Rotation and non-uniform scaling: **not supported**.
- JPEG Q20: **out of reach** in every profile tested.
- Minimum crop of **~256 px** per side when marking at 1024 px.
- Rescaling below ×0.75: under review.
- The corpus is **three photographs**, not a validated corpus.
- **The sender's name is not authenticated.** Anyone can type any name. What the
  system guarantees is that the recovered mark is exactly the one that was
  embedded, and that nobody can forge a valid one without the passphrase. Proving
  who is who is a separate identity problem.

**Image today, audio and video next.** The mark lives in the frequencies, which
is what lets the same mechanism carry over to audio and video. Only the image
branch is measured and demonstrated today. The repo keeps an older audio branch
(temporal LSB) that the internal audit marked as invalid
([docs/auditoria.md](docs/auditoria.md)); moving it to QIM on MDCT is pending
work, and it is not presented as working until it is measured.

## Use cases

- **Leak tracing.** Every download is marked with the identifier of whoever took
  it; if the file shows up outside, you know where it came from.
- **Content uploaded to a platform.** What a user uploads is marked with their
  identifier and the date. Logs can be disputed; the file cannot.
- **Local edit detection.** Region matching compares the mark cell by cell and
  points out where it no longer matches. It detects local edits; it never proves
  an image was *not* manipulated.

## Tech stack

- **Codec:** pure Python on NumPy, SciPy and Pillow, with `reedsolo` and
  `cryptography` (Argon2id, ChaCha20-Poly1305). No OpenCV.
- **Demo:** FastAPI + plain HTML/CSS/JS, no build step, self-hosted variable
  font.
- **Infra:** AWS defined with Terraform: CloudFront serves the front from S3, the
  API runs in a Lambda behind API Gateway, CI deploys through GitHub OIDC with no
  stored keys. Deployed with `scripts/deploy.sh`.

<details>
<summary>AWS architecture</summary>

![AWS architecture](docs/arquitectura-aws.png)

</details>

## Run it locally

Requires Python ≥ 3.11.

```bash
scripts/install.sh                                         # .venv with the codec + [dev,web] extras
.venv/bin/python -m uvicorn web.server:app --port 8000     # http://localhost:8000
```

Or with Docker, two services as in production:

```bash
docker compose up --build
# front + API → http://localhost:8080
# API only    → http://localhost:8000
```

Command-line codec and tests:

```bash
.venv/bin/python -m stego.cli embed  --in photo.jpg --out marked.png --passphrase '...'
.venv/bin/python -m stego.cli verify --in received.jpg --passphrase '...'
.venv/bin/pytest
```

The registry passphrase comes from `STEGO_REGISTRO`; the built-in default is for
the demo only. More in [docs/uso.md](docs/uso.md) and
[docs/operacion.md](docs/operacion.md).

## Repository structure

| Path | Contents |
|---|---|
| `src/stego/` | Codec: DCT + QIM, ChaCha20-Poly1305, Reed–Solomon, attack battery |
| `web/` | Demo: FastAPI + plain HTML/CSS/JS, no build step |
| `benchmarks/`, `docs/resultados.md` | Measurement and methodology |
| `tests/` | pytest suite (round trip, crop, JPEG, ECC, integrity) |
| `terraform/`, `scripts/deploy.sh` | AWS infra (CloudFront + S3 + Lambda) in Terraform |
| `deck/` | Presentation deck, a single self-contained HTML file |
| `docs/` | Architecture, audit, operation and usage notes (Spanish) |
| `PRODUCT.md`, `DESIGN.md` | Product and interface decisions |

## Team

team-12 · Platanus Hack 26: Bogotá

- Daniel Andrés Moreno Cruz ([@alinedmooner](https://github.com/alinedmooner))
- Brayan Elian Peña Jaimes ([@darkelian](https://github.com/darkelian))
- Carlos Mora ([@fozzy3](https://github.com/fozzy3))
- Brayan Alejandro Riveros ([@brayan-22](https://github.com/brayan-22))
- Cristian Stiven Guzman Tovar ([@cristiangt089](https://github.com/cristiangt089))

## License

GPL-3.0, see [LICENSE](LICENSE).
