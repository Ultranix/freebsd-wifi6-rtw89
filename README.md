# FreeBSD 16-CURRENT Wi-Fi 6 (802.11ax HE) & `rtw89` / `linuxkpi_80211` Patches

Standalone patch series and modified FreeBSD 16-CURRENT kernel sources enabling STA-mode Wi-Fi 6 (802.11ax HE), 2x2 MIMO, software A-MPDU RX reordering (256-frame HE BA window), and fixing `linuxkpi_80211` / `if_rtw89` association & disconnect UAF panics on Realtek `RTL8852BE`.

## Patch Series (`patches/`)

1. **`0001-net80211-linuxkpi-add-STA-mode-Wi-Fi-6-802.11ax-HE-s.patch`**
   - Adds STA-mode 802.11ax (HE) capability advertisement and association negotiation in `net80211` and `linuxkpi_80211` for `rtw89`.
2. **`0002-net80211-linuxkpi-enable-software-A-MPDU-RX-reorder-.patch`**
   - Enables software A-MPDU RX reordering (`M_AMPDU`) and 256-frame HE Block Ack window.
3. **`0003-linuxkpi_80211-set-HT-SMPS_OFF-unlock-2x2-MIMO-enabl.patch`**
   - Sets HT `SMPS_OFF` to unlock 2x2 MIMO, enables RX A-MSDU-in-AMPDU, and batches `rxq_task`.
4. **`0004-linuxkpi_80211-gracefully-reset-stale-lvif_bss-on-AU.patch`**
   - Gracefully resets stale `lvif_bss` on `AUTH -> AUTH` transitions instead of failing with `ENOTRECOVERABLE`.
5. **`0005-linuxkpi_80211-re-sync-scan_to_auth-immediately-when.patch`**
   - Re-syncs `lkpi_sta_scan_to_auth` immediately when `iv_bss` changes mid-transition.
6. **`0006-linuxkpi-80211-point-vif-bss_conf.bssid-at-vif-cfg.a.patch`**
   - Fixes a kernel panic (`vm_fault_lookup` UAF in `rtw89_vif_rx_stats_iter` -> `memcmp`) on `wlan0` disconnect / `wpa_cli reconfigure` by pointing `vif->bss_conf.bssid` at `vif->cfg.ap_addr` instead of the freed `ni->ni_bssid`.

## Modified Kernel Files (`src/`)

- `sys/compat/linuxkpi/common/include/linux/ieee80211.h`
- `sys/compat/linuxkpi/common/src/linux_80211.c`
- `sys/net80211/ieee80211_ht.c`
- `sys/net80211/ieee80211_ht.h`
- `sys/net80211/ieee80211_node.c`
- `sys/net80211/ieee80211_node.h`
- `sys/net80211/ieee80211_output.c`
- `sys/net80211/ieee80211_sta.c`
- `sys/net80211/ieee80211_var.h`

## Applying to FreeBSD 16-CURRENT

```sh
cd /path/to/freebsd-src
git am /path/to/freebsd-wifi6-rtw89/patches/*.patch
```

## Recommended Runtime Configuration (`configs/`)

Setting `roaming manual` in `/etc/rc.conf` prevents `net80211` from auto-associating to an unrelated AP before `wpa_supplicant` takes control (eliminating boot-time `lkpi_sta_scan_to_auth` collisions and cutting cold-boot Wi-Fi association to ~15s). See `configs/rc.conf.example` and `configs/wpa_supplicant.conf.example`.
