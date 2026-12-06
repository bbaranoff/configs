# configs

The desktop and system settings of the bench, taken out of osmo-operator on 2026-12-06
(history kept). The network configurations (Osmocom `*.cfg`, Asterisk `*.conf`, gprs,
tmpfiles, linphonerc) are in the `operator` repository; postmarketOS's in `pmos`.

| path | what |
|---|---|
| `bash/` | the shell prompt (`/etc/osmo-invite.bash`) |
| `conky/` | the conky panel, the dino, the moon, labgsm |
| `console/` | the console font (osmo-matrix) |
| `crypthome/` | the encrypted `/home` of the ISO (init, flash, rec, black box) |
| `plymouth/` | the boot themes (osmo-bts, travelling, chrome, pmos-spin) |
| `screenfetch/` | the screenfetch art |
| `wallpaper/`, `gsm-lab-*`, `osmo-balise-*` | wallpapers and the beacon |
| `open5gs/`, `srsran/` | the bench's 4G (Open5GS core, srsRAN eNB/UE, subscribers) |
| `info.html` | the information page of the desktop |

Expected at `/opt/GSM/configs` (`CONFIGS_ROOT`): osmo-operator's tools (wallpaper, conky,
plymouth, osmo-lte-install) and the ISO build read it there.
