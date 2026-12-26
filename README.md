# OrangeFox Recovery Device Tree — `veux` / `peux`

Modernized OrangeFox Recovery device tree for **POCO X4 Pro 5G / Redmi Note 11 Pro 5G / Redmi Note 11 Pro+ 5G / Redmi Note 11E Pro** (`veux` / `peux`), updated to build with newer OrangeFox manifests (`fox_14.1` / `fox_16.0` / `fox_12.1`) and **EscapeV-Kernel** (`sagarpm28/EscapeV-Kernel`).

## Credits
- Base device tree & vendor blobs (`OS1.0.1.0.TKCCNXM`): [cachiusa/orangefox_device_xiaomi_veux](https://github.com/cachiusa/orangefox_device_xiaomi_veux)
- Kernel: [sagarpm28/EscapeV-Kernel](https://github.com/sagarpm28/EscapeV-Kernel) (source credits: `@JHirohito`)

## Automated Builds (GitHub Actions)
Go to **Actions → Build OrangeFox Recovery (veux/peux) → Run workflow** and choose:
- `fox_branch`: `14.1` (default), `16.0`, or `12.1`
- `kernel_release_tag`: default `escapev-susfs-20261219-3d384cbf`
- `build_target`: `vendorbootimage` (default — recovery ramdisk lives in `vendor_boot` on `veux`/`peux`)

## Testing Safely
Always verify that your phone still has a working `boot.img` / `vendor_boot.img` backup before flashing.
```bash
fastboot flash vendor_boot_a vendor_boot.img
fastboot flash vendor_boot_b vendor_boot.img
fastboot reboot recovery
```
