# `aktiv-3aa-h`: Aktiv row for the 3AA 907 273 H (0012)

This recipe needs `FL_3AA907273___0012`. It was tested in a car. It changes 3 bytes in DB_50.

It is the same change as the Aktiv part of [`t5-kl15-aktiv`](t5-kl15-aktiv.md). A PQ cluster shows the "Aktiv"
checkbox only when FSG-Setup (BAP LSG 07 FCT `0x0E`) byte 0 bit `0x01` is set. The H clears this bit in the 2 places
where it makes the message. The patch sets the bit in both places.

| Block offset | Address | Old → new | |
|---|---|---|---|
| DB_50 `0xC839` | `0x7CC839` | `0D 02 01` → `0C 02 01` | FSG-Setup send: `BCLR` → `BSET` |
| DB_50 `0xCCE3` | `0x7CCCE3` | `0D 42 01` → `0C 42 01` | FSG-Setup periodic: `BCLR` → `BSET` |
| DB_50 `0x3FFF` | `0x7C3FFF` | `2C` → `2A` | app ROM-sum word `0x7C3FFE` |

Block CRC32: DB_50 `315A7D35`. Kl 15 does not change: the H still reads it from `0x572`.
