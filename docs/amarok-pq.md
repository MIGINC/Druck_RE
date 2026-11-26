# `amarok-pq`: the 2H6 (Amarok) app with MQB sensors on a PQ car

This recipe needs `FL_2H6907273___0003`. It was tested in a car. It changes 6 bytes in DB_50.

The 2H6 907 273 app runs on the same module hardware as the 5Q0 and the 3AA F and H. It decodes the MQB
**5Q0 907 275 B** sensors, and the 3AA app does not. It uses PQ BAP to the cluster on `0x6C8` and `0x6DD`, and it
reads Kl 15 from `0x570`. Outside an Amarok, 2 problems occur.

## C114CF0 without an Amarok cluster

When the calibration type is "Menu", the app sends BAP FCT `0x0D` as StatusAck, and it waits for an Ack from the
cluster. After 5 StatusAcks without an answer (approximately 110 s after wake-up), it sets **C114CF0**. Only the
Amarok cluster sends that Ack. The patch makes the timeout always go to its "passed" branch, as if the cluster sent
the Ack. Calibration, the menu store and the load selection do not change.

| Block offset | Address | Old → new | |
|---|---|---|---|
| DB_50 `0xF3EA` | `0x7CF3EA` | `04 61 08` → `20 09 A7` | `TBNE B,+8` → `BRA +9; NOP` |

## Aktiv row

Both senders of FSG-Setup (FCT `0x0E`) clear byte 0 bit `0x01`. When this bit is set, a PQ cluster shows the "Aktiv"
checkbox. When you clear the checkbox, the cluster sends the FCT `0x0D` SetGet that stores the pressures. Without the
bit, a PQ cluster has no row to store the pressures.

| Block offset | Address | Old → new | |
|---|---|---|---|
| DB_50 `0x13329` | `0x7D3329` | `0D 02 01` → `0C 02 01` | `BCLR` → `BSET` |
| DB_50 `0x137FD` | `0x7D37FD` | `0D 42 01` → `0C 42 01` | `BCLR` → `BSET` |

## Checksums

The app ROM-sum word `0x7C3FFE` changes by the same difference (low byte `5E` → `BF`). Block CRC32: DB_50 `2562631B`.

BAP details (FCT `0x0D` StatusAck and Ack, FSG-Setup): [BAP_RE](https://github.com/MIGINC/BAP_RE).
