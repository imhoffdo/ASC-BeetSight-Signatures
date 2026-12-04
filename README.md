# 🕶️ ASC-BeetSight-Signatures

![Feed Version](https://img.shields.io/badge/feed-2026.12.04.1-1A428A?style=flat)
![License](https://img.shields.io/badge/license-MIT-009D4F?style=flat)
![Format](https://img.shields.io/badge/format-JSON%20%28%3C16KB%29-00205C?style=flat)
![Integrity](https://img.shields.io/badge/integrity-SHA--384-005745?style=flat)
![Beets](https://img.shields.io/badge/powered%20by-sugar%20beets-009D4F?style=flat)

Public BLE smart-glasses signature feed for **BeetSight** ESP32-S3 proximity sensors, maintained by **Amalgamated Sugar Company** for internal security teams, partners, and the open-source community.

## 📡 Live Feed Endpoints

| Artifact | Raw URL |
| --- | --- |
| **Signatures JSON** | `https://raw.githubusercontent.com/imhoffdo/ASC-BeetSight-Signatures/main/signatures.json` |
| **SHA-384 Checksum** | `https://raw.githubusercontent.com/imhoffdo/ASC-BeetSight-Signatures/main/signatures.json.sha384` |

## 🔐 Integrity Verification (SHA-384)

Every release of `signatures.json` is accompanied by a standard `sha384sum` digest in [`signatures.json.sha384`](signatures.json.sha384).

- **Current Version:** `2026.12.04.1`
- **SHA-384 (Hex):** `cccd29249361def5a1898410a7a26f5e13f6ac4f3fe3a95c2244d67c2bc97bd2ad3b6f04d05b040531cd2c6720ea1936`
- **SRI:** `sha384-zM0pJJNh3vWhiYQQp6JvXhP2rE8/46lcIkTWfCvJe9KtO28E0FsEBTHNLGcg6hk2`

**Linux / macOS:**
```bash
curl -fsSLO https://raw.githubusercontent.com/imhoffdo/ASC-BeetSight-Signatures/main/signatures.json
curl -fsSLO https://raw.githubusercontent.com/imhoffdo/ASC-BeetSight-Signatures/main/signatures.json.sha384
sha384sum -c signatures.json.sha384
```

**Windows (PowerShell):**
```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/imhoffdo/ASC-BeetSight-Signatures/main/signatures.json" -OutFile "signatures.json"
(Get-FileHash .\signatures.json -Algorithm SHA384).Hash.ToLower()
```

## 📋 Feed Coverage

| Category | Count | Source |
| --- | ---: | --- |
| **Bluetooth SIG Company IDs** | 25 | Bluetooth SIG Assigned Numbers (`high`, `medium`, `low` confidence tiers) |
| **16-bit BLE Service UUIDs** | 1 | Public smart-glasses GATT/advertisement services (`0xFD5F`) |
| **Advertising Name Keywords** | 15 | Case-insensitive local-name prefixes |
| **IEEE MA-L OUI Prefixes** | 5 | Public vendor OUI allocations (supplementary) |

> [!NOTE]
> `signatures.json` is kept compact (**< 16 KB**) so ESP32-S3 BeetSight units can download, validate, and persist it directly to LittleFS (`/signatures.json`).

## 🔄 Updating Sensors

- **Web Console:** Open your BeetSight unit's HTTPS UI and click **Check for Latest List**.
- **Declarative API / OpenTofu:** Push a verified `signatures.json` payload directly via `POST /api/signatures`.

## 📄 License

MIT License — Amalgamated Sugar Company.
