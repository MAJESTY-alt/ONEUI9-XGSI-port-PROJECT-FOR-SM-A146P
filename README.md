One UI 9 GSI Port Project — Samsung Galaxy A14 5G (SM-A146P)

Project Overview

This project explores the adaptation and compatibility of the One UI 9 GSI (Android 17) on the Samsung Galaxy A14 5G (SM-A146P).

The goal is to investigate hardware compatibility, system stability, performance, and the overall usability of One UI 9 on this device.

This is an experimental community project. It is not an official Samsung firmware release and is not affiliated with Samsung.

Important Disclaimer — Read Before Using

- Use at your own risk. The maintainers are not responsible for device damage, data loss, bootloops, or other issues resulting from using this GSI.
- This project has only been tested by booting through DSU Loader.
- Installation through Fastboot has not been tested or confirmed.
- This is a Generic System Image (GSI), not a device-specific ROM.
- Hardware compatibility, stability, and performance are not guaranteed.
- Some device-specific features may be missing, broken, or behave unexpectedly.
- Results may vary depending on device variant, firmware, vendor implementation, and installation method.
- Always keep a backup of important data and a known-working original system before experimenting.

Do not assume that successful DSU booting means the image is safe to flash permanently.

Downloading the Full GSI Image

The release image is distributed in compressed Zstandard (".zst") chunks to make downloading and hosting easier.

You must combine the downloaded chunks and decompress them to restore the original ".img" file.

Step 1 — Download all compressed parts

Download every Zstandard chunk provided in the release.

Do not rename the files or skip any chunk. Keep all downloaded parts in the same directory.

Step 2 — Install Zstandard

On Termux, install the required tools:

pkg update
pkg install zstd coreutils

Step 3 — Navigate to the download directory

For example, if the files are in your Android Downloads folder:

cd /storage/emulated/0/Download

Step 4 — Combine the compressed chunks

Use the following command, adjusting the filename pattern if the release uses a different naming convention:

cat XSGI_A17_UI9.img.zst.part_* > XSGI_A17_UI9.img.zst

This combines the chunks in filename order into one compressed Zstandard stream.

Important: Make sure all parts are present and their filenames sort in the intended order.

Step 5 — Decompress the combined file

Run:

zstd -d XSGI_A17_UI9.img.zst -o XSGI_A17_UI9.img

Wait until decompression finishes. The resulting file should be the full GSI image.

Step 6 — Verify the extracted image

Check the file:

ls -lh XSGI_A17_UI9.img
file XSGI_A17_UI9.img
sha256sum XSGI_A17_UI9.img

Compare the SHA-256 output with the checksum published alongside the release.

Do not use the image if the checksum does not match.

Installation and Testing Status

Installation method| Status
DSU Loader| Tested; successfully booted
Fastboot| Not tested
Permanent partition flashing| Not confirmed

The current successful test was performed using DSU Loader on a Samsung Galaxy A14 5G (SM-A146P).

This does not establish compatibility with other Samsung A14 variants or other devices.

Known Testing Notes

Observed during initial testing:

- One UI 9 / Android 17 successfully booted.
- Wi-Fi connectivity worked.
- Mobile data worked.
- Audio playback worked.
- Dolby Atmos worked.
- Quick Share worked.
- Camera functionality was tested using GCam.
- Bluetooth file transfer did not work.
- Always-On Display was not working.
- Fingerprint and SMS functionality remain unverified.

This list reflects initial observations, not a guarantee of functionality in every release.

Contributions and Bug Reports

Contributions, compatibility reports, and reproducible bug reports are welcome.

When reporting an issue, please include:

- Exact device model and variant.
- Current firmware and vendor version.
- Installation method.
- Steps to reproduce the issue.
- Relevant logs or screenshots, when available.

Please distinguish confirmed bugs from features that have not yet been tested.

Final Note

This project is an ongoing experiment focused on exploring One UI 9 GSI compatibility with the Samsung Galaxy A14 5G.

Successful booting is only the beginning. Further testing is necessary before making any claims about daily-driver stability or complete hardware support.

Experiment carefully, keep backups, and proceed at your own risk.
