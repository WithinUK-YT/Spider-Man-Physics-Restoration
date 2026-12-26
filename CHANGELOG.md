# Release notes

## 1.0.0 · 26 December 2026

Initial release for **Marvel’s Spider-Man Remastered** on Windows x64, build `4.0630.0.0`.

- Adjusts physics timing and ragdoll contacts to help enemies and debris carry their momentum through the first impact.
- Adds three rooftop rescue modes and separate options for momentum, joint resistance, smooth edges, collision recovery and gravity.
- Includes local installation detection, manual selection, full-file checks, a verified backup and **Restore original**.

**Known issue** — Limbs can still clip through surfaces or judder. Disabling rescues may interfere with missions.

## File verification

The Windows player archive is `SM-Physics-Restoration-Windows-1.0.0.zip`. It contains the installer and `START-HERE.txt`. The checksums below identify the prepared v1.0.0 build. They do not certify safety.

To check the extracted installer, open PowerShell in the extracted folder and run

```powershell
Get-FileHash -LiteralPath .\PhysicsRestoration.exe -Algorithm SHA256
```

**Installer SHA-256**

```text
4ef998af76e94b653bf4e82ea32c99386df5fdae7b248447ffb6ca5eacccfffe
```

**Windows ZIP SHA-256**

```text
2802262e02e044ed460d1e93622e143f848256acdd761537d5ecb702651dfb3d
```

If a hash differs, stop and check the file and version before running it.

[Installation, options and recovery](README.md)
