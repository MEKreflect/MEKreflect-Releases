# MEKreflect-Releases

Official signed and Apple-notarized public release distribution for MEKreflect macOS Apple Silicon (`arm64`) binaries, published by **MEKREFLECT CONSULTANTS DOOEL Skopje** (`MK/P/2026/631`).

All macOS artifacts in this repository are code-signed and notarized under Apple Developer ID organization **MEKREFLEKT KONSULTANTS D.O.O.E.L.** (`TeamIdentifier=UQBGWBWKAD`).

## Release `v1.0.0` Public Bundles (`darwin-arm64`)

| Asset | Purpose | SHA-256 |
| --- | --- | --- |
| `MEKProof-darwin-arm64.dmg` | Apple-notarized MEKProof desktop verification and proof studio disk image | `7c2265115049512c83a7158cf1361c27a9eedae539dfa6eec8d4a0050148438f` |
| `mek-cli-darwin-arm64.zip` | Signed and notarized CLI bundle (`cli/mek-mcp-proxy`, `cli/mekshield-gatewayd`, `cli/mek-attest-verify`, `config/policy_default_v2.json`, `share/eval_v1.lic`) | `8081a441259786ec56eb34cc435b23b885d7152fc04c7a79272179ab87635181` |
| `SHA256SUMS.txt` | Authoritative SHA-256 digest manifest for `v1.0.0` assets | Verified alongside release downloads |

Download the `v1.0.0` release assets from the [GitHub Releases page](https://github.com/MEKreflect/MEKreflect-Releases/releases/tag/v1.0.0).

## Offline Integrity and Notarization Verification

After downloading `MEKProof-darwin-arm64.dmg`, `mek-cli-darwin-arm64.zip`, and `SHA256SUMS.txt` into the same directory, verify digests, Apple stapled notarization, and Developer ID code signatures offline:

### 1. Verify SHA-256 Checksums

```sh
shasum -a 256 -c SHA256SUMS.txt
```

Expected output:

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

### 3. Verify Signed CLI Binaries (`mek-cli-darwin-arm64.zip`)

Unpack the archive and verify each Mach-O binary signature strictly:

```sh
mkdir -p mek-cli-v1.0.0
unzip -q mek-cli-darwin-arm64.zip -d mek-cli-v1.0.0
codesign --verify --strict --verbose=2 \
  ./mek-cli-v1.0.0/cli/mek-mcp-proxy \
  ./mek-cli-v1.0.0/cli/mekshield-gatewayd \
  ./mek-cli-v1.0.0/cli/mek-attest-verify
```

Confirm the signing authority and `TeamIdentifier=UQBGWBWKAD`:

```sh
codesign -dv --verbose=4 ./mek-cli-v1.0.0/cli/mek-mcp-proxy 2>&1 | grep -E "Authority=|TeamIdentifier="
```

Run built-in self-tests:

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
- **Website and Licensing:** [https://mekreflect.com](https://mekreflect.com) | [https://mekreflect.com/pricing/](https://mekreflect.com/pricing/)
- **Source and Open-Source Suites:** [https://github.com/MEKreflect](https://github.com/MEKreflect)
