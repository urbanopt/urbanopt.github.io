---
layout: default
title: Other Details
parent: Residential Workflows
grand_parent: Workflows
nav_order: 5
---

## Other Details

Other modeling details are described for the following categories:

- [Modeling Notes](#modeling-notes)
- [GeoJSON Schema](#geojson-schema)
- [Assumptions](#assumptions)

### Modeling Notes

- The building footprint drawn and contained in the GeoJSON does not determine the footprint of individual modeled units.
- Floor area is divided by the number of residential units to determine the floor area of each individual unit.
- Individual footprints are determined using this unit floor area and an aspect ratio, 2 by default (i.e., front/back walls are twice as long as left/right walls); see [Geometry: Aspect Ratio](#geometry-aspect-ratio).
- Single-Family Detached home models may contain unconditioned non-living spaces that are included as part of the total building area, such as a garage. As a result energy use intensities (EUIs) for homes, often calculated in units of kBtu/sqft/yr, will vary based on the unconditioned floor area if total building area is used for the calculation. Alternatively, conditioned floor area can be used for such calculations.
- Home models for all building types may be heated only, cooled only, or both heated and cooled.
  - Partial Conditioning: heating and cooling may be applied to just a portion of the living space of the home or to the entire living space. Representation of partial conditioning of the living space of a home is accomplished by adding ideal air load system to heat and cool the unconditioned portion of the living area. In this situation, district heating or cooling loads may show up in end uses for the home.
  - Undersized Mechanical System: District heating or cooling loads may also show up in end uses when a designed mechanical system cannot meet the load required to maintain thermostat temperatures. An example would be an evaporative cooling system in a hot humid climate.
  - For both the partially conditioned and undersized examples, it is possible for reporting or post processing to filter out these unintended district heating and cooling loads.
- It is important to know, that unlike the commercial models that will result in unmet heating or cooling hours, the residential models will not have any unmet heating or cooling hours. To understand how the HVAC system is conditioning for home models, users should look at district heating and cooling loads.

### GeoJSON Schema

The [URBANopt GeoJSON schema](https://github.com/urbanopt/urbanopt-geojson-gem/blob/develop/lib/urbanopt/geojson/schema/building_properties.json) differentiates between sets of **required** and **optional** fields for Single-Family Detached, Single-Family Attached, and Low-Rise Multifamily residential buildings.

**Required** fields:

|             Field             |  Data Type   |                                                                                             Enums                                                                                                                     |                                    Notes                                    |
| ----------------------------- | ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| floor_area                    | number       |                                                                                                                                                                                                                       | Total conditioned floor area.                                               |
| footprint_area                | number       |                                                                                                                                                                                                                       | First floor conditioned floor area.                                         |
| number_of_stories_above_ground| integer      |                                                                                                                                                                                                                       | 1 to 4 for Single-Family Detached and Single-Family Attached.               |
| number_of_stories             | integer      |                                                                                                                                                                                                                       | Includes foundations.                                                       |
| number_of_bedrooms            | integer      |                                                                                                                                                                                                                       | Must be > 0. At most 12 per dwelling unit.                                  |
| number_of_residential_units   | integer      |                                                                                                                                                                                                                       | Single-Family Attached and Low-Rise Multifamily only.                       |
| foundation_type               | string       | (1) slab<br>(2) crawlspace - vented<br>(3) crawlspace - unvented<br>(4) crawlspace - conditioned<br>(5) basement - unconditioned<br>(6) basement - conditioned<br>(7) ambient                                         | Excluding (4) and (6) for Low-Rise Multifamily.                             |
| attic_type                    | string       | (1) attic - vented<br>(2) attic - unvented<br>(3) attic - conditioned<br>(4) flat roof                                                                                                                                | Excluding (3) for Low-Rise Multifamily. Stories > 1 for (3).                |

When `hpxml_directory` is given, only `number_of_stories_above_ground`, `foundation_type` and, for Single-Family Attached and Low-Rise Multifamily, `number_of_residential_units` remain required; see [Pre-Built HPXML Files](building_inputs.md#pre-built-hpxml-files).
Values outside the ranges above stop the run with an error that names the BuildResidentialHPXML options file lacking a matching option.

**Optional** fields:

|             Field             |     Type     |                                                                                             Enums                                                                                                                                 |                                    Notes                                    |
| ----------------------------- | ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| roof_type                     | string       | (1) Gable<br>(2) Hip                                                                                                                                                                                                              | NA when attic type is flat roof.                                            |
| occupancy_calculation_type    | string       | (1) asset<br>(2) operational                                                                                                                                                                                                      |                                                                             |
| number_of_occupants           | integer      |                                                                                                                                                                                                                                   | For operational calculations. At most 12 per dwelling unit.                 |
| year_built                    | integer      |                                                                                                                                                                                                                                   | Defaults to 2000. Used to estimate the default air leakage.                 |
| maximum_roof_height           | number       |                                                                                                                                                                                                                                   | Feet. Defaults to 8 ft per story above ground. Divided by the stories above ground and rounded to 0.5 ft, it sets the ceiling height, which must be 6 to 15 ft. |
| geometry_unit_orientation     | number       | North=0, East=90, South=180, West=270                                                                                                                                                                                             | Single-Family Detached and Single-Family Attached only. Direction the front of each unit faces, rounded to the nearest of 16 compass points. Defaults to South. |
| geometry_unit_aspect_ratio    | number       |                                                                                                                                                                                                                                   | Ratio of front/back wall length to left/right wall length for each unit, excluding any protruding garage wall area. Defaults to 2. |
| system_type                   | string       | (1) electric resistance<br>(2) furnace<br>(3) boiler<br>(4) central air conditioner<br>(5) room air conditioner<br>(6) evaporative cooler<br>(7) air-to-air heat pump<br>(8) mini-split heat pump<br>(9) ground-to-air-heat-pump  |                                                                             |
| heating_system_fuel_type      | string       | (1) electricity<br>(2) natural gas<br>(3) fuel oil<br>(4) propane<br>(5) wood                                                                                                                                                     |                                                                             |
| onsite_parking_fraction       | number       | (1) No (0)<br>(2) Yes (1)                                                                                                                                                                                                         | For Single-Family Detached only.                                            |
| hpxml_directory               | string       |                                                                                                                                                                                                                                   | Relative to the ``xml_building`` folder. See [Pre-Built HPXML Files](building_inputs.md#pre-built-hpxml-files). |
| template                      | string       |                                                                                                                                                                                                                                   | See [Customizable Template](building_inputs.md#customizable-template)       |
| characterize_residential_buildings_from_buildstock_csv    | string       |                                                                                                                                                                                                       | See [ResStock Samples](building_inputs.md#resstock-samples)                 |
| resstock_buildstock_csv_path                              | string       |                                                                                                                                                                                                       | See [ResStock Samples](building_inputs.md#resstock-samples)                 |
| uo_buildstock_mapping_csv_path                            | string       |                                                                                                                                                                                                       | See [ResStock Samples](building_inputs.md#resstock-samples)                 |

### Assumptions

A summary of modeling assumptions baked into the baseline mapper is given below.

#### Geometry: Aspect Ratio
The aspect ratio of individual units of the building is 2 unless the feature sets `geometry_unit_aspect_ratio`.

#### Geometry: Foundations
For buildings with a crawlspace foundation, the foundation walls are 4 ft high, with 1 ft above grade.
For buildings with a basement foundation, the foundation walls are 8 ft high, with 1 ft above grade.
For buildings with an ambient foundation (i.e., raised on piers), the foundation height is 4 ft.
Crawlspace and basement foundations include 9.25 in rim joists.

#### Geometry: Walls
The average height of walls adjacent to living space is 8 ft unless the feature sets `maximum_roof_height`, which is divided by the number of stories above ground.

#### Geometry: Neighbors
It is assumed that buildings have no neighbors.

#### Geometry: Orientation
For Single-Family Detached and Single-Family Attached buildings, 100% of the building units are oriented to the South unless the feature sets `geometry_unit_orientation`.
For Low-Rise Multifamily buildings, 50% of the building units are oriented to the South while the other 50% are oriented to the North; `geometry_unit_orientation` does not apply.

#### Geometry: Garages
For Single-Family Detached buildings with garages, the size of the garage depends on the floor area.
The garage is assumed to be a 1-car (12 ft wide) for buildings 2500 ft<sup>2</sup> or less, and 2-car (24 ft wide) for buildings greater than 2500 ft<sup>2</sup>.
The garage is 20 ft deep, on the right side of the unit, and is also assumed to protrude from the building 100% (i.e., no portion of it is tucked within the building).

#### Geometry: Corridor
For Low-Rise Multifamily buildings, no corridor is modeled (i.e., entrances to individual units are from the exterior of the building).

#### Fuel Types: Appliances
The fuel type of the cooking range, oven, and clothes dryer is assumed to match the fuel type of the heating system.
When the heating fuel is fuel oil or wood, the cooking range, oven, and clothes dryer are electric.

#### Fuel Types: Water Heating
The fuel type of the water heater is assumed to match the fuel type of the heating system, including fuel oil and wood.