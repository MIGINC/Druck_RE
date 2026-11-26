# Module families and cross-flashing

Read this before you flash an ODX for one part number onto a module with a different part number. The `907 273` modules
come in three families. Each family has its own bootloader and its own ident check. An app from one family does not run
on the bootloader of a different family.

## The three families

| Family | Part numbers (ODX) | Ident check in the ODX | Bootloader |
|---|---|---|---|
| **Old Beru** | 3AA 907 273 (none), `_`, A to E (SW `0008`, `0010`); 7P6 907 273 (none), `_`, A to G (SW `0008`) | Spare part number, and ECU hardware **version** `H05` to `H09` | Old. ODX blocks `FD_0`, `FD_1`, `FD_2` |
| **New Beru, on 5Q0 hardware** | 5Q0 907 273 (none), A to G; 3AA 907 273 F, G, H, J (SW `0011`, `0012`); 2H6 907 273 (none), A; 7P6 907 273 H to M | Spare part number, and ECU hardware **number** `5Q0907273` or `5Q0907273A` | New (the 5Q0 bootloader). ODX blocks `FD_30`, `FD_50`, `FD_51` |
| **Huf (Audi, Bentley)** | 4M0 907 273 B, C; 36A 907 273 (none), A | Spare part number, and ECU hardware version `H04` | Huf |

The hardware number and the hardware version are in the module's identification data. You can read them with a
diagnostic tool before you flash.

All the patches in this repo are for the **new Beru** family.

## Cross-flash in the new Beru family

The modules in this family use the same hardware and the same bootloader. Each ODX accepts a module with the hardware
number `5Q0907273` or `5Q0907273A`, but it also checks the spare part number. Each ODX accepts these spare part numbers:

| ODX | Spare part numbers that it accepts |
|---|---|
| `FL_5Q0907273___0011` | 5Q0 907 273 (none), A to G |
| `FL_2H6907273___0003` | **5Q0 907 273 B, C**; 2H6 907 273 (none), A |
| `FL_3AA907273___0011` (F) | 3AA 907 273 F, H |
| `FL_3AA907273___0012` (H) | 3AA 907 273 F, G, H, J |

- The 2H6 ODX accepts a 5Q0 907 273 B or C module. This is the usual way to put the Amarok app on a 5Q0 module
  (the `amarok-pq` recipe).
- The 3AA F and H ODX files do not accept a 5Q0 spare part number. A tool that obeys the ODX ident check stops.
- The F and H ODX files accept each other's spare part numbers. You can flash an H module with the F software, and an F
  module with the H software.

## Cross-flash between families: do not do it

Do not try to make a tool skip the ident check to put an app from one family on a module from a different family:

- **Old app on a new module:** the old app reads its dataset at a different address, and it calls functions in the old
  bootloader. On the new bootloader these addresses contain bootloader code.
- **New app on an old module:** the new app expects the new bootloader and the new data layout. Nobody has examined the
  old bootloader. The hardware can also be different: in the emulator, the old app needs board settings that the new board does not have.
- **Huf app on a Beru module:** the 4M0 app does not start on the 5Q0 bootloader in the emulator.

If you have an old Beru module (3AA A to E, 7P6 A to G), use the old software. These modules do not need a firmware change for
the Aktiv row: they show it when byte 0, bit 5 (value `0x20`) of the parametrisation dataset is set. Tested in the emulator only.

## 3AA F or 3AA H: which clusters

F and H are the same platform, but they tell the cluster different BAP versions. The cluster uses the module only
if it has a matching BAP object.

| Build | BAP version (PV / DF) | Clusters |
|---|---|---|
| 3AA F, and the old 3AA B and D | 3.0 / 4.0 | Older PQ35/46 and T5 clusters, and the newer ones |
| 3AA H, 2H6, 5Q0 | 3.1 / 4.3 | Only the newer clusters (for example the Passat B7 `5N0 920 883` SW 1008/1104, the CC, the Amarok) |

- The F is proven in a T5 (an older cluster) with the `t5-kl15-aktiv` recipe.
- The older clusters have only 3.0 objects, so they never start BAP with a 3.1 module. The result is no tyre pressure
  menu and the fault C114CF0. We found this from the newer cluster's code, and applied it to the older ones. We did
  not read the older clusters' code.
- If you do not know which cluster the car has, the F is the safer choice.
