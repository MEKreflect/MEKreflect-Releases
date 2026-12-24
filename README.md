# MEKreflect-Releases

Official signed and Apple-notarized public release distribution for MEKreflect macOS Apple Silicon (`arm64`) binaries (MEKShield CLI suite and MEKProof desktop studio).

All macOS artifacts distributed via GitHub Releases are Apple Developer ID signed, notarized for macOS 14 Sonoma or newer on Apple Silicon, and accompanied by published SHA-256 manifests.

## Release `v1.0.0` Public Bundles (`darwin-arm64`)

| Asset | Purpose | SHA-256 |
| :-- | :-- | :-- |
| `MEKProof-darwin-arm64.dmg` | Apple-notarized MEKProof desktop verification and proof studio disk image | `7c2265115049512c83a7158cf1361c27a9eedae539dfa6eec8d4a0050148438f` |
| `mek-cli-darwin-arm64.zip` | Signed and notarized CLI bundle (`cli/mek-mcp-proxy`, `cli/mekshield-gatewayd`, `cli/mek-attest-verify`, `config/policy_default_v2.json`, `share/eval_v1.lic`) | `8081a441259786ec56eb34cc435b23b885d7152fc04c7a79272179ab87635181` |
| `SHA256SUMS.txt` | Authoritative SHA-256 digest manifest for `v1.0.0` assets | `27ad3555513df98cbaf4f1ff8e4914251df8b682eadb3a870bf77e2264ec13d1` |

Download the `v1.0.0` release assets from the [GitHub Releases page](https://github.com/MEKreflect/MEKreflect-Releases/releases/tag/v1.0.0) or install via Homebrew:

```sh
brew install MEKreflect/tap/mekreflect && brew test mekreflect
```

## Offline Integrity and Notarization Verification

### 1. Download Assets, Verify SHA-256 Checksums, and Cross-Check Out of Band

Download `SHA256SUMS.txt` alongside the `v1.0.0` release archives, verify checksums locally, and cross-check digests out of band against `mekreflect.com`:

```sh
curl -fsSLO https://github.com/MEKreflect/MEKreflect-Releases/releases/download/v1.0.0/SHA256SUMS.txt
curl -fsSLO https://github.com/MEKreflect/MEKreflect-Releases/releases/download/v1.0.0/mek-cli-darwin-arm64.zip
curl -fsSLO https://github.com/MEKreflect/MEKreflect-Releases/releases/download/v1.0.0/MEKProof-darwin-arm64.dmg
shasum -a 256 -c SHA256SUMS.txt
curl -fsSL https://mekreflect.com/developers/SHA256SUMS | grep -E "mek-cli-darwin-arm64\.zip|MEKProof-darwin-arm64\.dmg"
```

Expected checksum output:

```text
MEKProof-darwin-arm64.dmg: OK
mek-cli-darwin-arm64.zip: OK
```

### 2. Verify Apple Notarization Ticket and Gatekeeper Acceptance (`MEKProof-darwin-arm64.dmg`)

```sh
xcrun stapler validate MEKProof-darwin-arm64.dmg
spctl -a -vv -t open --context context:primary-signature MEKProof-darwin-arm64.dmg
```

Expected output includes:

```text
The validate action worked!
MEKProof-darwin-arm64.dmg: accepted
source=Notarized Developer ID
origin=Developer ID Application: MEKREFLEKT KONSULTANTS D.O.O.E.L. (UQBGWBWKAD)
```

After copying `MEKProof.app` to `/Applications`, verify its bundle signature with Team Identifier pinning:

```sh
codesign --verify --deep --strict --verbose=2 \
  -R '=anchor apple generic and certificate leaf[subject.OU] = "UQBGWBWKAD"' \
  /Applications/MEKProof.app
```

### 3. Verify Signed CLI Binaries (`mek-cli-darwin-arm64.zip`)

Unpack the archive and enforce cryptographic Team Identifier pinning (`TeamIdentifier=UQBGWBWKAD`) across all three Mach-O binaries:

```sh
mkdir -p mek-cli-v1.0.0
unzip -q mek-cli-darwin-arm64.zip -d mek-cli-v1.0.0
codesign --verify --strict --verbose=2 \
  -R '=anchor apple generic and certificate leaf[subject.OU] = "UQBGWBWKAD"' \
  ./mek-cli-v1.0.0/cli/mek-mcp-proxy \
  ./mek-cli-v1.0.0/cli/mekshield-gatewayd \
  ./mek-cli-v1.0.0/cli/mek-attest-verify
```

Confirm the signing authority chain and `TeamIdentifier=UQBGWBWKAD` across all three binaries:

```sh
for bin in mek-mcp-proxy mekshield-gatewayd mek-attest-verify; do
  echo "=== ${bin} ==="
  codesign -dv --verbose=4 "./mek-cli-v1.0.0/cli/${bin}" 2>&1 | grep -E "Authority=|TeamIdentifier="
done
```

Expected signing output for each binary:

```text
Authority=Developer ID Application: MEKREFLEKT KONSULTANTS D.O.O.E.L. (UQBGWBWKAD)
Authority=Developer ID Certification Authority
Authority=Apple Root CA
TeamIdentifier=UQBGWBWKAD
```

Run built-in self-tests (`mek-attest-verify` runs standalone with no license key required; `share/eval_v1.lic` is a time-bounded local evaluation license valid through `2027-02-07 UTC`):

```sh
cd mek-cli-v1.0.0
./cli/mek-mcp-proxy doctor --json
./cli/mek-mcp-proxy --self-test --json
./cli/mekshield-gatewayd --self-test --license ./share/eval_v1.lic --json
./cli/mek-attest-verify --self-test --json
```

## Signing Identity and Legal Notice

- **Apple Developer Organization:** `MEKREFLEKT KONSULTANTS D.O.O.E.L.`
- **Apple Team Identifier:** `UQBGWBWKAD`
- **Corporate Entity:** `MEKREFLECT CONSULTANTS DOOEL Skopje`
- **Entity Alignment:** `MEKREFLEKT KONSULTANTS D.O.O.E.L.` is the Macedonian-registry phonetic transliteration (`K` vs `C`) on the Apple Developer ID certificate for `MEKREFLECT CONSULTANTS DOOEL Skopje`. See [mekreflect.com/legal/#entity-alignment](https://mekreflect.com/legal/#entity-alignment).
- **Patent Status:** Patent pending (`MK/P/2026/631`)
- **Out-of-Band Digests:** [mekreflect.com/developers/SHA256SUMS](https://mekreflect.com/developers/SHA256SUMS)
- **Repository Documentation and Workflow License:** Apache License 2.0 (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). Distributed macOS binaries are governed by their applicable evaluation and commercial terms at [mekreflect.com/terms/](https://mekreflect.com/terms/).
- **Website and Licensing:** [mekreflect.com](https://mekreflect.com/) | [mekreflect.com/pricing/](https://mekreflect.com/pricing/)
- **Source and Open-Source Suites:** [github.com/MEKreflect](https://github.com/MEKreflect)
