# MIB2 head unit as a second BAP client (`*-temp-mib2` recipes)

> **WARNING:** THESE RECIPES ARE NOT TESTED IN A MODULE OR IN A CAR. THEY ARE FOR AN UPCOMING MIB2 MOD. They do
> nothing useful without that mod and a gateway route. Do not flash them for any other reason.

There are 2 recipes. Each one is the full set for its module: its `-temp` recipe and this change. There is no
version without the temperatures.

| Recipe | Base | ODX it needs |
|---|---|---|
| `amarok-pq-temp-mib2` | `amarok-pq-temp` | `FL_2H6907273___0003` |
| `t5-kl15-aktiv-temp-mib2` | `t5-kl15-aktiv-temp` | `FL_3AA907273___0011` |

## What it does

A stock PQ module answers BAP requests (LSG `0x07`) from one client only, the cluster on CAN ID `0x6C8`. The MQB
5Q0 module answers two clients: the cluster and the head unit. These recipes give the PQ apps the same second client,
so that an MIB2 head unit can show the pressures and the temperatures.

- The module accepts requests on **`0x67A`** (BAP_Anzeige_02). This is the ID that the PQ head unit already uses for
  its BAP requests to other modules.
- It answers on its usual ID **`0x6DD`**. The cluster and the head unit both receive the same answer.
- Each function except FCT `0x14` (TireSizeList) gets a second receive binding. FCT `0x14` stays cluster-only, so a
  head-unit request for it gets no answer.
- The module ignores frames on `0x67A` for other LSGs: no answer, no fault, no reset.

The patch changes these things:

1. It adds `0x67A` to the app's CAN receive table.
2. It puts a jump in the BAP receive function to a small code part (19 bytes). This code gives frames from `0x67A`
   a separate handle.
3. It adds a second receive row for each function (15 or 17 rows), in erased flash in the fixed page.
4. It adjusts the ROM sum.

| Recipe | DB_50 bytes | DB_51 bytes | ROM sum `0x7C3FFE` |
|---|---|---|---|
| `amarok-pq-temp-mib2` | 12 | 533 | `3821` → `85BD` |
| `t5-kl15-aktiv-temp-mib2` | 9 | 478 | `06AA` → `8843` |

The ROM sum values are from the `-temp` recipe to this recipe.

## What else you need

- **The head unit:** an MIB2 with a mod that adds a TPMS client on `0x67A`. This mod is not released yet.
- **The gateway:** a route for `0x6DD` from the module's bus to the infotainment CAN. The stock gateway already sends
  `0x67A` from the infotainment CAN to the module. Without the `0x6DD` route the head unit never receives an answer.

On a car without these, the module behaves as with its `-temp` recipe. It already receives the radio's own `0x67A`
frames for other modules, and it ignores them.

## Tested

Only in the emulator, with the same firmware images that these recipes make:

- Requests on `0x67A` got answers. Requests on `0x6C8` got the same answers as before.
- FCT `0x14` and other LSGs on `0x67A` got no answer and caused no fault and no reset.
- An earlier build of the 2H6 change used CAN ID `0x6B7` instead of `0x67A`. With that build, an emulated module
  worked with a real MIB2 on the bench and showed pressures and temperatures. Nobody has done this test with `0x67A`.

Nobody has flashed these recipes onto a module.

BAP details: [BAP_RE](https://github.com/MIGINC/BAP_RE).
