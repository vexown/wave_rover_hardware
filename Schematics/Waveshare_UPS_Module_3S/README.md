# Waveshare UPS Module 3S: protection and battery limits

Used twice: in the rover (HardwareList item 4) and in the handheld controller
(item 15), both with 3x Sanyo NCR18650GA cells.

## Parts on the board

| Part | What it is | Source |
|------|------------|--------|
| Protection IC | ABLIC **S-8254AAN** (3-/4-cell battery protection, 16-pin TSSOP) | Marking read by eye on the handheld's board; hard to read, so a best guess. The rover's board is not checked. |
| Battery monitor | TI INA219, I2C address 0x41, shunt R27 | Schematic in this folder |

## Protection IC thresholds (S-8254AAN)

From the ABLIC S-8254A Series datasheet, Rev.5.4_00, Table 1 ("Product Name
List"). All values are per cell: the IC checks each cell on its own.

| Threshold | Value |
|-----------|-------|
| Overdischarge detection (output cut off) | 2.50 V ± 0.08 V |
| Overdischarge release | 3.00 V ± 0.10 V |
| Overcharge detection | 4.250 V ± 0.025 V |
| Overcharge release | 4.150 V ± 0.050 V |
| Overcurrent detection 1 (voltage on the sense resistors) | 0.10 V ± 0.025 V |
| 0 V battery charge | Enabled |

The variant is the letter after "S-8254AA" in the part name. Other variants
cut off at anything from 2.00 V to 3.00 V, so if the marking is read again
and turns out different, look the values up again in the same table.

## Cell limits (Sanyo NCR18650GA)

From Sanyo's "Lithium Ion Battery Specification", file no. NCR18650-566,
issue 2015/1/15 (a preliminary issue, for cell type NCR18650GA).

| Limit | Value | Section |
|-------|-------|---------|
| Discharging end voltage | 2.5 V (discharge should end above it) | 5.5, 10.1 (2) |
| Never discharge below | 2.0 V | 10.1 (3) |
| Recommended overdischarge protection | about 2.2 V | 10.2 (2) |
| Below 2.5 V | charge with pre-charge only, max 0.33 A | 10.1 (1) |
| Charging voltage | 4.20 V ± 0.03 V | 5.7 |
| Pack overcharge protection, recommended | under 4.25 V including tolerance | 10.2 (2) |
| Continuous discharge current | max 10 A | 5.9 |

## What that means

- Discharge: the IC cuts off at 2.42 V to 2.58 V per cell, which is at the
  cells' end voltage and above their 2.0 V floor. The device behind the
  module loses power with no warning when it does.
- Charge: the IC's overcharge detection (up to 4.275 V with tolerance) sits
  slightly above Sanyo's recommended limit (under 4.25 V). It only matters if
  the charger fails; a working charger stops at 4.20 V.
- The INA219 measures the whole pack, not single cells. A shutdown triggered
  from its reading needs a margin above 3 x 2.58 V, because one weaker cell
  can sit below pack voltage / 3.
