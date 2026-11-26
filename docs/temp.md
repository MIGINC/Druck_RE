# Tyre temperatures (`*-temp` recipes)

There are 4 recipes:

- `t5-kl15-aktiv-temp`, `aktiv-3aa-h-temp` and `amarok-pq-temp`. Each one is its base recipe and this change.
- `5q0-temp`, for the stock 5Q0 0011.

The two untested `-temp-mib2` recipes also contain this change. See [`mib2.md`](mib2.md).

## What it does

All of these apps measure the tyre temperatures and make the BAP message for them. The message is LSG 07 FCT `0x12`,
`[00][FL][FR][RL][RR][spare]`, and each wheel value is °C + 60. Before the first telegram from a wheel, the value is
`BB`. `FF` means that there is no wheel. The function table of the app also has a row for `0x12`.

The problem is that the module does not put `0x12` in its **FunctionList** (FCT `0x03`, `38 07 D9 00…`), so the
cluster never asks for it. The Audi builds announce `0x12`, but the VW builds do not.

At start-up, the app registers the FunctionList from a pointer. A small function (`LDD #addr; RTC`) gives that pointer.
The address is the RAM copy of a stored block (NvM block), and the app loads this block from the module's D-Flash.
An ODX cannot write the D-Flash. The default value of the block is in the program flash, in the fixed page, so a 16-bit
pointer can get to it.

The patch makes 3 changes:

1. It points the function at the flash default, not at the RAM copy (2 bytes).
2. It changes the third byte of the default from `D9` to `F9`. This adds FCT `0x12` (1 byte).
3. It adjusts the ROM sum of the app by the same difference.

No other part of the app reads the RAM copy. The app has generated access functions for the block, but it never
calls them. Thus nothing else changes. The D-Flash and the learned sensors stay the same. If you flash the original
ODX, the change goes away.

| Recipe | DB_50: pointer | DB_51: `D9` → `F9` | ROM sum `0x7C3FFE` |
|---|---|---|---|
| `t5-kl15-aktiv-temp` | `0x81CA`: `103B` → `42D6` | `0xC2D8` | `05BD` → `06AA` |
| `aktiv-3aa-h-temp` | `0x81D3`: `10E1` → `437C` | `0xC37E` | `172A` → `1718` |
| `amarok-pq-temp` | `0x191C0`: `1768` → `4879` | `0xC87B` | `37BF` → `3821` |
| `5q0-temp` | `0x18A76`: `1770` → `4810` | `0xC812` | `C105` → `C0F6` |

## Will my cluster show it?

- **MQB (5Q0 on an MQB car):** The MQB cluster has a tyre temperature display. A different version of this change
  was tested in a car and shows temperatures there. Nobody has run `5q0-temp` yet, in a car or in the emulator.
- **PQ:** No stock PQ cluster shows FCT `0x12`. The SW1104 cluster accepts the message and shows nothing new. You need
  a cluster or a head unit that reads it, for example a modified cluster firmware or an MIB2 set up for the PQ module.
  On a stock PQ cluster the recipe has no visible effect and causes no problem.

## Tested

The emulator test used 4 learned sensors with different temperatures. The 3AA F (`t5-kl15-aktiv-temp`), the 3AA H
(`aktiv-3aa-h-temp`) and the 2H6 (`amarok-pq-temp`) did these things:

- They announced `38 07 F9`.
- They included `0x12` in GetAll (45 bytes).
- They sent the 4 temperatures.
- They did not reset.

The same images without the change announced `38 07 D9` and did not send `0x12`. The 5Q0 build has only a static
check. Its code is the same, and the tool finds it by pattern.

BAP details: [BAP_RE](https://github.com/MIGINC/BAP_RE).
