# Power and utilities

The integrated Industry 5.0 concept, including gravity storage, algae-energy
research boundaries, human-centered controls, and engineering gates, is
documented in [Industry 5.0 power system](industry-5.0-power-system.md). That
concept is not a construction design or authorization.

## Separate compute from total facility load

The supplied documents cite approximately 850–1,000 W for one 30-unit
biological rack, including some life-support equipment. Applying that source
figure to two racks gives 1.7–2.0 kW of rack load. This is a source-based
planning calculation, not a measured facility demand.

It does **not** establish that the whole building uses less power than lights,
or that the whole facility load is below 2 kW. Loads not yet quantified include
HVAC, wet-lab equipment, freezers, controls, networking, lighting, receptacles,
gas systems, pumps, battery charging, and standby-generator auxiliaries.

## Preliminary load schedule

| Load group | Planning input | Evidence required |
|---|---|---|
| Two biological racks | 1.7–2.0 kW, source-derived | Vendor load profile, included/excluded equipment, peak/startup data |
| HVAC / filtration | TBD | Site-specific engineering estimate and operating schedule |
| Wet-lab equipment | TBD | Nameplate and duty-cycle inventory |
| Control/network room | TBD | Equipment list, redundancy design, measured heat |
| Lighting / general loads | TBD | Electrical design and occupancy assumptions |
| UPS losses / recharge | TBD | Selected topology, autonomy, and recovery profile |
| Standby generation | 20–30 kW proposed by source | Engineer's critical-load and starting-current study; fuel and emissions review |
| Gravity storage | No capacity assumed | Site/product-specific performance, structural, interconnection, safety, and lifecycle review |
| Optional renewable generation | No capacity assumed | Site resource, structural, interconnection, winter-yield, and lifecycle study |
| Algae research/process loads | No capacity or output assumed | Separately approved scope, process balance, safety review, and independent metering |

## Energy calculation

Annual energy is not the same as installed capacity. For a constant load:

`annual kWh = average kW × operating hours per year`

Use measured interval data and a stated utilization schedule when available.
Report rack energy separately from whole-building energy and include seasonal
HVAC variation.

## Resilience questions

- Which loads are critical, and what is the allowable interruption for each?
- What autonomy is required for UPS, generator fuel, and safe shutdown?
- Can the site support the utility service and proposed three-phase equipment?
- How are generator testing, emissions, noise, fuel storage, and maintenance
  handled?
- What is the safe response to power loss, temperature excursions, and
  communications failure?

The source's generator size and grid-impact claims are not engineering
recommendations. A licensed engineer must define and verify the design.

## Power-system concept

Use utility service as the planning baseline. Distinguish the UPS's no-break
and safe-shutdown role from longer-duration backup, and consider gravity
storage only as a conditional, vendor-verified energy-storage option. Storage
does not generate energy. Do not size critical service around speculative
algae-derived electricity or biodiesel. Algae-based power and bioillumination
are optional, separately governed research demonstrations; bioillumination is
not building or emergency lighting. See the linked concept for operating
priorities, Industry 5.0 crosswalk, evidence gates, and performance measures.

Before any system is sized, define critical loads, allowable interruption,
safe-state behavior, and autonomy; collect equipment and site data; and obtain
qualified electrical, mechanical, safety, and regulatory review. Meter whole
facility, rack, major process, storage, and generation boundaries separately.
