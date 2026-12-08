---
layout: default
title: Building Inputs
parent: Residential Workflows
grand_parent: Workflows
nav_order: 2
---

## Building Inputs

HPXML files are built based on feature information contained in the GeoJSON file.
The [GeoJSON Schema](other_details#geojson-schema) section lists the required and optional GeoJSON fields.

The HPXML file is built by OpenStudio-HPXML's BuildResidentialHPXML measure, whose arguments take named options (e.g., `3 ACH50` or `Wood Stud, R-13`) defined in its `resources/options/*.tsv` files.
Following the assignment of fields from the GeoJSON file (e.g., building type, number of stories, floor area), every other argument takes the measure's default option, and anything the options leave unspecified is defaulted by the OpenStudio-HPXML workflow when the model is built.
Optionally, input values may be *further* refined/adjusted using either a customizable template or samples from the [ResStock™](https://www.nlr.gov/buildings/resstock.html) workflow. An alpha release of the ResStock samples workflow is included in URBANopt version 0.13.0.
Alternatively, a pre-built HPXML file may be supplied for a feature.

- [Default Values](#default-values)
- [Customizable Template](#customizable-template)
- [ResStock Samples](#resstock-samples)
- [Pre-Built HPXML Files](#pre-built-hpxml-files)

After all arguments are assigned input values and an HPXML file is built, a translator measure is then applied to construct an OpenStudio<sup>&copy;</sup> building model.

### Default Values

The [Input Defaults](https://openstudio-hpxml.readthedocs.io/en/latest/workflow_inputs.html#input-defaults) section of the [OpenStudio-HPXML documentation](https://openstudio-hpxml.readthedocs.io/en/latest/index.html) describes how HPXML fields may be defaulted.
Defaults are generally based on **ANSI / RESNET / ICC Std. 301 (2019)**.

For example, the air leakage infiltration rate of the building (i.e., air changes per hour at 50 Pascals obtained from a blower door measurement) is not specified using feature information from the GeoJSON file.
BuildResidentialHPXML's default air leakage option is `Average`, a qualitative description from which OpenStudio-HPXML estimates an ACH50 value using, among other things, the year the building was built (the optional `year_built` field, 2000 if not given).

The air leakage infiltration rate of the building may be changed from this default (e.g., to 7 ACH50 or 20 ACH50) using either approach described in the following [Customizable Template](#customizable-template) and [ResStock Samples](#resstock-samples) sections.

The `feature.xml` HPXML file in a feature's run folder holds only the inputs that were assigned.
OpenStudio-HPXML applies its defaults when it builds the model and writes the complete, defaulted HPXML file to `in.xml` in the same folder; look there to see the values that were simulated.

### Customizable Template

An optional template enumeration may be specified for each feature in the GeoJSON file.
See the [GeoJSON Schema](other_details#geojson-schema) optional fields section for the specific template field name.
The assignment of various argument values contained in *TSV lookup files* depend on the specified template enumeration.
Customizable template enumerations that are applicable to residential buildings:

- `Residential IECC <year> - Customizable Template Sep 2020`
- `Residential IECC <year> - Customizable Template Apr 2022`

for `<year> = 2006, 2009, 2012, 2015, 2018`.

The various arguments that may be assigned input values use mappings contained in the following [TSV lookup files](https://github.com/urbanopt/urbanopt-example-geojson-project/tree/develop/example_project/mappers/residential/template/iecc):

- clothes_dryer.tsv
- clothes_washer.tsv
- cooling_system.tsv
- dishwasher.tsv
- enclosure.tsv
- heat_pump.tsv
- heating_system.tsv
- mechanical_ventilation.tsv
- refrigerator.tsv
- water_heater.tsv

Argument values found in these lookup files span across the following categories:

- enclosure (insulation levels, air leakage, etc.)
- heating/cooling systems (types, efficiencies, etc.)
- appliances (refrigerator, clothes washer, etc.)
- mechanical ventilation
- water heating

Each lookup file assigns BuildResidentialHPXML option names (e.g., `3 ACH50` for air leakage) by climate zone, template year and, where relevant, system type and fuel.
All argument values for the previous categories may be customized by manually adjusting values in the lookup files, or a new customizable template with unique argument values may be created as described below.
A customized value must be an option name from the matching BuildResidentialHPXML options file (in `resources/residential-measures/resources/hpxml-measures/BuildResidentialHPXML/resources/options` in the project); a name that isn't there causes an error.
Where a lookup file's `Source` column mentions "Closest options", the code requirement falls between available options and the closest one is used.
The enumeration names include "Residential IECC 20XX" because a variety of enclosure, window, duct insulation, and whole-home air leakage assumptions are based on the different IECC model code years to illustrate how templates can be used to approximate different levels of efficiency.
Note that not all possible assumptions have been aligned with IECC requirements (e.g., see above regarding defaults), but the users can further customize these templates as needed for specific projects.

The residential workflows in URBANopt are designed to be flexible and extensible to adapt to specific user projects.
The building models are created on the basis of default assumptions made for different building components within lookup files, grouped together within a template, and assigned to the building feature in the feature file.
To modify the models, these templates and the underlying assumptions can be customized, or a new template with unique assumptions can be created.
The URBANopt example project includes alternate customizable "Residential IECC 20XX - Customizable Template Apr 2022" templates (e.g., for modeling homes where some types appliances are not present and/or efficiency of certain appliances/equipment needs to be adjusted) and illustrates how these could be assigned to the building features.

The specific assumptions made in these customized templates for different building equipment in the lookup files are:

- Clothes Dryer: The `None` option is used, i.e., no clothes dryer is present.
- Clothes Washer: The `None` option is used, i.e., no clothes washer is present.
- Dishwasher: The `None` option is used, i.e., no dishwasher is present.
- Refrigerator: A less efficient refrigerator (`574 kWh/yr, 100% Usage`, the closest option to 600 kWh/yr) is used.
- Water heater: Less efficient water heaters are used for each fuel, with hot water fixtures at 75% usage.

The enclosure lookup depends only on the IECC year, so it is the same for both template months.
The heating, cooling, heat pump and mechanical ventilation lookups have no Apr 2022 rows: for these templates, a warning is logged and the values assigned from the GeoJSON fields (e.g., `system_type`) are kept.
This customized template is assigned to the low-rise residential building features in the [alternate combined example project feature file](https://github.com/urbanopt/urbanopt-example-geojson-project/blob/develop/example_project/example_project_combined_alternate.json).
It is to be noted that these values are meant to be representative to illustrate how templates can be used to customize the workflow for different communities and are not based on an actual community or formal study.
Users should ensure that specific assumptions in their templates are accurate for the homes/communities they are modeling.

### ResStock Samples

As of v0.13.0, optional boolean and path fields may be set in GeoJSON features to indicate assignment of argument values corresponding to mapped ResStock parameters.
See the [GeoJSON Schema](other_details#geojson-schema) optional fields section for specific boolean and path field names.
Set `characterize_residential_buildings_from_buildstock_csv` to `true` and give one of these paths, relative to the project folder:

- `resstock_buildstock_csv_path`: a ResStock **buildstock CSV file** directly sampled from a project, or
- `uo_buildstock_mapping_csv_path`: a **mapping CSV file** whose rows give a GeoJSON feature ID (`Feature ID` column) and that feature's set of ResStock parameters.

A feature needs only one of the two paths; if both are given, `resstock_buildstock_csv_path` is used.
These three fields may also be set in the GeoJSON's `project` section, which applies them to every feature that doesn't set its own.

**Important:** the CSV files must use the parameter and option names of the ResStock version included with URBANopt (see `resources/residential-measures/resources/options_lookup.tsv` in the project).
ResStock renamed many options (for example, `AC, SEER 13` is now `AC, SEER2 12.4`), so buildstock and mapping CSV files made for earlier URBANopt versions, or with an earlier version of the Urban System Generator, need to be regenerated.

The buildstock CSV file stores a collection of Parameter/Option pairs, organized by ResStock Building ID, that have been sampled from a set of statistical distributions derived from U.S. residential housing stock characterization data.
An example of a buildstock CSV file is given [here](https://github.com/NatLabRockies/resstock/blob/develop/test/base_results/baseline/annual/buildstock.csv).
Each sample (i.e., row of the buildstock CSV file) represents several individual dwelling units within the actual housing stock.

ResStock maps individual dwelling unit samples into OpenStudio-HPXML argument values using the:

- [options_lookup.tsv](https://github.com/NatLabRockies/resstock/blob/develop/resources/options_lookup.tsv) file
- [ResStockArguments](https://github.com/NatLabRockies/resstock/tree/develop/measures/ResStockArguments) OpenStudio measure
- [ResStockArgumentsPostHPXML](https://github.com/NatLabRockies/resstock/tree/develop/measures/ResStockArgumentsPostHPXML) OpenStudio measure, which adjusts the HPXML file after it is built (e.g., it treats the air leakage of attached and apartment units as the unit's total leakage)

Each row of the buildstock CSV file, therefore, becomes a building model created from mapped model input values.
The basic OpenStudio-HPXML/ResStock/URBANopt workflow is depicted in the flow chart below.

![os-hpxml-resstock-workflow](../../doc_files/os-hpxml-resstock-workflow.png)

URBANopt connects to ResStock by either:

- matching sampled buildstock CSV file sample row(s) to GeoJSON feature properties (e.g., building type, number of stories, floor area), or
- matching the row of the buildstock CSV file by GeoJSON feature ID

Once the appropriate ResStock Building ID from the buildstock CSV file is identified, argument values corresponding to sampled Parameter/Option pairs can be assigned.
Note that some argument assignments from the options_lookup.tsv file are ignored if they conflict with defined properties in the GeoJSON feature.
For example, the "County" parameter maps various weather-related arguments, but location is already defined in the GeoJSON file.

Previously defaulted input values are thus refined using argument value assignments corresponding to representative ResStock samples.
In the case of the air leakage infiltration rate example from above, ResStock explicitly samples "ACH50" options for its "Infiltration" parameter.
If the identified ResStock Building ID has a corresponding sampled "7 ACH50" option, this would result in overriding the default `Average` option with `7 ACH50`.
The [Housing Characteristics](https://resstock.readthedocs.io/en/latest/workflow_inputs/characteristics.html#housing-characteristics) section of the [ResStock documentation](https://resstock.readthedocs.io/en/latest/index.html) describes all parameters sampled by ResStock.

ResStock samples are defined at the individual dwelling unit level.
Therefore, with the exception of stochastic occupancy schedules, this workflow duplicates dwelling units for Single-Family Attached and Low-Rise Multifamily buildings.
Building units have variation across schedules but not in terms of their:

- attic type (e.g., vented, adiabatic)
- foundation type (e.g., slab, adiabatic)
- orientation (e.g., North, South)
- location (e.g., corner unit, top unit)

After each feature's HPXML file is built (containing 1 or more dwelling units), OpenStudio-HPXML's [HPXMLtoOpenStudio](https://github.com/NatLabRockies/OpenStudio-HPXML/tree/master/HPXMLtoOpenStudio) OpenStudio measure is applied to translate and construct an OpenStudio building model.
The building model is then simulated using OpenStudio/EnergyPlus.

### Pre-Built HPXML Files

Instead of building an HPXML file from the GeoJSON fields, a feature may use an HPXML file you supply.
Set the feature's `hpxml_directory` field to the name of a folder inside the project's `xml_building` folder (e.g., `"hpxml_directory": "17"` for `xml_building/17`).
The folder must contain exactly one HPXML file; for Single-Family Attached and Low-Rise Multifamily buildings, that one file describes all dwelling units of the building, as separate `Building` elements with `WholeSFAorMFBuildingSimulation` set to `true`.
The example project's feature 17 uses this path; `xml_building/17/README.md` describes how its file was generated.

The GeoJSON feature still needs:

- `building_type`, `number_of_stories_above_ground` and `foundation_type`, which are required for all residential features;
- `number_of_residential_units` for Single-Family Attached and Low-Rise Multifamily buildings, which must equal the number of dwelling units in the HPXML file.

Leave out `template` and the ResStock fields for these features: the HPXML file determines the model.
URBANopt's feature reports take the number of stories from `number_of_stories_above_ground`, not from the file, so keep it consistent with the file.

The HPXML file must be valid for the version of OpenStudio-HPXML included with URBANopt (HPXML schema version 5.0, namespace `http://hpxmlonline.com/2025/12`).
Files made for earlier URBANopt versions (HPXML schema version 4.2) need these changes:

- the namespace (`http://hpxmlonline.com/2023/09` becomes `http://hpxmlonline.com/2025/12`) and `schemaVersion` (`4.2` becomes `5.0`);
- `none` becomes `not present` for interior finish, exterior shading and siding types;
- `WholeSFAorMFBuildingSimulation` must be `false` (or absent) for a single-family detached home;
- when every duct is in conditioned space, duct leakage to outside may total at most 12.5%; OpenStudio-HPXML now stops with "Duct leakage to outside is too high" above that.

Alternatively, regenerate the file by running the feature from its GeoJSON fields and copying the resulting `feature.xml` from the run folder.

### Urban System Generator

The new Urban System Generator module can be used to generate the **Buildstock CSV File** mentioned above. For more information on that workflow, go to the [Urban System Generator](./usg.md) page.
