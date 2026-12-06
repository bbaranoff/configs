# configs

The desktop and system settings of the bench, taken out of osmo-operator on 2026-12-06
(history kept). The network configurations (Osmocom `*.cfg`, Asterisk `*.conf`, gprs,
tmpfiles, linphonerc) are in the `operator` repository; postmarketOS's in `pmos`.
## Installing them: `install_configs`

    configs                       # the sets, where each goes, whether it is in place
    sudo install_configs          # installs the selected sets (configs install)
    sudo install_configs prompt   # one set
    sudo dpkg-reconfigure osmo-banc-configs    # choose the sets (configs select)

Sets: `osmocom` (/etc/osmocom), `mobile` (~/.osmocom/bb/mobile.cfg, and the one of root),
`asterisk` (/etc/asterisk, from pbx), `profile` (/etc/profile.d:
aliases, gnuarm, wg - `profile/`), `prompt`, `console`, `info`, `srsran`. The first four are
selected by default. A file already there and different is kept as `FILE.avant-configs`.

The `osmocom`, `mobile` and `asterisk` files are the templates of the operator and pbx
repositories RENDERED with every variable at its default value (MCC 001, MNC 01, ARFCN, Ki,
IMSI...: `operator/rendre_configs`); a raw template (`__MCC__`) is never installed.

The package runs `install_configs --auto` at install with the selection, and again each time
another package writes into /etc/osmocom or /etc/asterisk (dpkg trigger). `--auto` writes a file
only when it is missing or when what is there is not a configuration of the bench: a raw
template, or the stock file of an Osmocom or Asterisk package (replaced, kept as
`FILE.avant-configs`). A file edited by hand, or named in `/etc/osmocom/.proteges`, stays.
`sudo install_configs` (no `--auto`) and `dpkg-reconfigure` put the whole selection back.
If apt asks about a configuration file of /etc/osmocom ("modified since installation"), keep
the current one (N, the default); answering Y is repaired by the trigger, or by `osmocom` at its next start.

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
