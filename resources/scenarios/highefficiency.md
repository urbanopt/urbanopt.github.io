---
layout: default
title: High Efficiency Scenario
parent: Scenarios
grand_parent: Resources
nav_order: 2
---

The High Efficiency scenario is defined by applying the HighEfficiency MapperClass to each feature in the FeatureFile.
The HighEfficiency MapperClass inherits the required basic inputs from the Baseline MapperClass and applies additional energy efficiency measures. Below is the list of the added OpenStudio measures that define this Mapper.

## Measures
The OpenStudio measures used in the HighEfficiency Mapper are as the following:

- **IncreaseInsulationRValueforExteriorWalls**: An OpenStudio measure used to increase the R-Value of insulation for exterior walls by a specific value.
- **ReduceElectricEquipmentLoadsByPercentage**: An OpenStudio measure used to reduce the electric equipment loads by a specific percentage value.
- **ReduceLightingLoadsByPercentage**: An OpenStudio measure used to reduce the lighting loads by a specific percentage value.
- **BuildResidentialModel**: An OpenStudio "meta-measure" that calls measures from the OpenStudio-HPXML workflow. Applies only to the three low-rise residential building types. The mapper replaces the baseline's BuildResidentialHPXML options with better ones, picked by comparing the properties in BuildResidentialHPXML's option tables:
  - the wall: the option of the same construction type with the smallest assembly R-value at least 20% above the baseline's, such as `Wood Stud, R-13` to `Wood Stud, R-19`. When no wood stud wall reaches that, a double wood stud wall;
  - televisions and other plug loads: 90% of the baseline usage;
  - the refrigerator: the next lower rated annual consumption, at 90% of the baseline usage;
  - the clothes washer, clothes dryer and dishwasher: the next more efficient option of the same fuel and type, at 75% of the baseline usage;
  - lighting and the cooking range: 75% of the baseline usage;
  - water fixtures: low flow, at 75% of the baseline usage.

  Where the exact usage level isn't available, the closest level below it is used. The run log lists each upgrade. Heating and cooling equipment is unchanged. The upgrades apply to buildings described by the GeoJSON file, with or without a template. Buildings that use ResStock samples or an HPXML directory run as in the Baseline Scenario.
