# `t5-kl15-aktiv`: 3AA 907 273 F (0011) for the T5 (PQ25)

This recipe needs `FL_3AA907273___0011`. It was tested in a T5. It changes 9 bytes in 2 blocks.

## Kl 15 from `0x570`

When Kl 15 (ignition) goes off, the module stores the current pressures in its D-Flash. At the next start it loads
them again. The 3AA F reads Kl 15 from `ZAS_1` `0x572`, byte 0 bit 1. PQ35 and PQ46 cars send that frame, but a T5
(PQ25) does not. Thus the module never sees the ignition go off, and it never saves the pressures. At each start it
shows no values until the sensors transmit again.

`BSG_Last` `0x570` has Kl 15 in the same bit (byte 0 bit 1), and the 2H6 (Amarok) app reads it from there. The patch
moves the entry in the CAN receive table of the module from `0x572` to `0x570`. The handle and the buffer stay the
same, so the code that reads them does not change.

| Block offset | Address | Old → new | |
|---|---|---|---|
| DB_51 `0xCD5D` | `0x7F4D5D` | `FFFF` → `0570` | RX table slot 23 (570 mod 37): ID |
| DB_51 `0xCD94` | `0x7F4D94` | `FF` → `03` | slot 23: handle 3 |
| DB_51 `0xCD61` | `0x7F4D61` | `0572` → `FFFF` | slot 25: freed |
| DB_51 `0xCD96` | `0x7F4D96` | `03` → `FF` | |

`0x570` **replaces** `0x572`. The patch does not add it as a second source. If both frames are on the bus, Kl 15 follows
the frame that came last. It then changes each time that the two frames do not agree, and the module saves many times
at each shutdown. A car that has `0x572` but not `0x570` on the module's bus loses the save. Thus this recipe is only
for the PQ25.

## Aktiv row

A PQ cluster shows the "Aktiv" checkbox on the tyre pressure settings page only when the module sets FSG-Setup
(BAP LSG 07 FCT `0x0E`) byte 0 bit `0x01`. The older 3AA builds (B and D) set it from the dataset. The F clears it in
both places where it makes the message, but the on and off function (FCT `0x0D`) is still in the app. The patch
changes both `BCLR` instructions to `BSET`:

| Block offset | Address | Old → new | |
|---|---|---|---|
| DB_50 `0xC7E0` | `0x7CC7E0` | `0D 02 01` → `0C 02 01` | FSG-Setup send: `BCLR 2,X,#$01` → `BSET` |
| DB_50 `0xCC62` | `0x7CCC62` | `0D 42 01` → `0C 42 01` | FSG-Setup periodic: `BCLR 2,Y,#$01` → `BSET` |

When you clear the checkbox, the system switches off. The module still saves and loads the pressures while it is off.
When the module learns a set of wheels, the system switches on again.

## Checksums

The app calculates a byte sum of its pages and compares the result with the word at `0x7C3FFE`. If they are not the
same, it sets B200000 after approximately 17 minutes. Thus the patch changes that word by the same difference:
`05C1` → `05BD`. Block CRC32s: DB_50 `5346AB8F`, DB_51 `98149EF3`.

BAP details of FSG-Setup and FCT `0x0D`: [BAP_RE](https://github.com/MIGINC/BAP_RE).
