# ict-support

Ovladače, které se instalují přes JumpCloud. Soubory ani jejich umístění neměňte bez úpravy instalačních skriptů.

## Kontrolní součty SHA-256

| Soubor | Umístění | SHA-256 |
|---|---|---|
| `CanonGenericPrinterDriver.zip` | `master` | `fbef1322928ae9f6881d19e97c38ed8f9d2a92e53cebca7b1df5541dafb08742` |
| `CP210x_Universal_Windows_Driver.zip` | `master` | `80f1795e957f029a2d01d197c7801e91acb2fa3630404c832ee580ff1c8ff4a0` |
| `HPUniversalPrintDriver.zip` | `master` | `e445dc8681c11a0c6849bc989092cb0c71bd0501e007e5d60a1e299d7702462d` |
| `RicohGenericPrinterDriver.zip` | release `ricoh-driver` | `835fa45270565073ec345eb09da513224087c9b7ad9ae8b20820b42576ddf22c` |

Ověření ve Windows (PowerShell): `Get-FileHash .\soubor.zip -Algorithm SHA256`

Při výměně ovladače upravte i součet v této tabulce.
