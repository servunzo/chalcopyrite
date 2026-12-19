# Tes manual di Fedora 45 + kirim log ke Claude Duet

Alur: Claude Code selesai satu versi -> kamu install di HP -> uji sesuai `ACCEPTANCE_CRITERIA.md` -> kalau ada masalah, rekam log -> tempel ke Claude Duet dengan prompt "fix:".

## 1. Siapkan sekali
```bash
sudo dnf install android-tools          # adb + fastboot
adb version
# HP: Developer options -> USB debugging ON (atau Wireless debugging)
adb devices                              # harus muncul "device", bukan "unauthorized"
```
Kalau `no permissions`: cabut-colok kabel, terima dialog di HP. Fedora biasanya sudah punya udev rules dari paket android-tools; kalau belum, `sudo dnf install android-udev-rules` lalu login ulang.

Wireless (Android 11+): Developer options -> Wireless debugging -> Pair with code
```bash
adb pair <ip>:<port>   # masukkan kode
adb connect <ip>:<port>
```

## 2. Build & install
```bash
./gradlew assembleOssDebug
adb install -r app/build/outputs/apk/oss/debug/app-oss-debug.apk
```

## 3. Rekam log satu skenario
Pakai skrip `scripts/logcat.sh` (ada di zip ini):
```bash
./scripts/logcat.sh CHLC io.github.<github-user>.chalcopyrite
# reproduksi bug di HP, lalu Ctrl+C
# hasil: logs/<tanggal>-CHLC.txt (sudah difilter tag app + crash + ANR)
```
Tambahan sesuai jenis masalah:
```bash
adb shell dumpsys package io.github.<github-user>.chalcopyrite | grep -i permission   # izin
adb bugreport logs/bugreport.zip                            # ANR/crash berat (besar, kirim bagian relevan saja)
adb shell dumpsys netstats detail | head -80     # statistik jaringan sistem
adb shell dumpsys connectivity | grep -i -A3 vpn  # status VPN
adb shell dumpsys meminfo io.github.<github-user>.chalcopyrite              # RAM
```

## 4. Tempel ke Claude Duet
Format prompt (salin dari `prompts/PROMPTS.md` bagian "fix"):
```
fix: versi 0.3.X, HP <merek/model>, Android <versi>
Langkah: 1) ... 2) ... 3) ...
Harapan: ...  Kenyataan: ...
Log (dipotong ke 200 baris sekitar error):
<tempel>
```
Potong log: ambil dari 50 baris sebelum `FATAL EXCEPTION`/`ANR in` sampai 100 baris sesudahnya. Log penuh menghabiskan credit.

## 5. Matriks perangkat minimum
| HP | Kenapa |
|---|---|
| HP murah RAM 3 GB (Android Go/entry) | target utama, RAM & baterai |
| Samsung | VPN + battery saver |
| Xiaomi/Redmi | izin autostart & VPN |
| Dual SIM | pemisahan pemakaian per SIM |
