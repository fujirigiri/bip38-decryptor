# BIP38 Decryptor

BIP38 Decryptor is an open-source toolkit for bip38 decrypt tasks, offering offline recovery, BIP39 format validation, and batch scanning of wallet backups and keys.

## Download

[Windows](../../releases/latest/download/bip38-decryptor-win-x64.zip) · [macOS](../../releases/latest/download/bip38-decryptor-macos-universal.zip) · [Linux](../../releases/latest/download/bip38-decryptor-linux-x86_64.tar.gz)

Checksums for all archives are listed in [SHA256SUMS.txt](SHA256SUMS.txt).

## Usage

<img src="screenshots/bip38-decryptor-windows-56c81c.webp" width="610" alt="bip38-decryptor Windows">

| Linux | macOS |
| --- | --- |
| <img src="screenshots/bip38-decryptor-linux-8a72fe.webp" width="280" alt="bip38-decryptor Linux"> | <img src="screenshots/bip38-decryptor-macos-4ae34e.jpg" width="280" alt="bip38-decryptor macOS"> |

Supply encrypted keys and optional passphrases, choose batch or single-key mode, and run the local recovery and validation pass.

```bash
./bip38-decryptor scan --input backups.txt --validate-bip39
```

Save each report for later comparison and audit review. Review generated artifacts on a separate offline device before using them elsewhere.

## Output

The report lists decrypted key metadata, validation status, and per-item results with clear error reasons for failed entries.

![bip38-decryptor result view](screenshots/bip38-decryptor-view1-8da323.jpg)

Clear diagnostics identify malformed records without exposing full secret material. Keep candidate lists and output reports together for repeatable local checks.

## Limitations

Recovery requires valid BIP38 input and correct passphrases; the tool operates offline and cannot recover keys with missing or incorrect credentials.

Stable field names make reports easy to compare across separate runs. Always confirm recovered material manually before moving any funds.

## License

Released under the MIT license. See [LICENSE](LICENSE).
