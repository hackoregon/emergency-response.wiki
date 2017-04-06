# Portland Fire and Rescue Data Dictionary

A description of the data contained in the schema received from PF&R.

**Source:** PF&R Access database uploaded to the team Google Drive (for now)

## Schema

What follows is a hierarchy of the tables in the `fire` schema.  For one table to be a child of another implies that the child adds context to a value in a column of the parent.  It follows that the primary key(s) of the child acts as a foreign key in the parent.

* [[inctimes|Data-Dictionary#inctimes-table]]
  * [[incident|Data-Dictionary#incident-table]]
    * [[alarmlevel|Data-Dictionary#alarmlevel-table]]
    * [[mutualaid|Data-Dictionary#mutualaid-table]]
    * [[typenaturecode|Data-Dictionary#typenaturecode-table]]
    * [[incsitfound|Data-Dictionary#incsitfound-table]]
      * [[incsitfoundsub|Data-Dictionary#incsitfoundsub-table]]
        * [[incsitfoundclass|Data-Dictionary#incsitfoundclass-table]]
  * [[responder|Data-Dictionary#responder-table]]
    * [[responderunit|Data-Dictionary#responderunit-table]]
      * [[station|Data-Dictionary#station-table]]
      * [[agency|Data-Dictionary#agency-table]]
  * [[timedesc|Data-Dictionary#timedesc-table]]


* [[fblocks|Data-Dictionary#fblocks-table]]
* [[fma_shapes|Data-Dictionary#fma_shapes-table]]


* [[census_educational_attainment|Data-Dictionary#census_educational_attainment-table]]
* [[census_food_stamps|Data-Dictionary#census_food_stamps-table]]
* [[census_geographical_mobility|Data-Dictionary#census_geographical_mobility-table]]
* [[census_health_insurance|Data-Dictionary#census_health_insurance-table]]
* [[census_household_income|Data-Dictionary#census_household_income-table]]
* [[census_household_language|Data-Dictionary#census_household_language-table]]
* [[census_households_65plus|Data-Dictionary#census_households_65plus-table]]
* [[census_housing_tenure|Data-Dictionary#census_housing_tenure-table]]
* [[census_median_household_income|Data-Dictionary#census_median_household_income-table]]
* [[census_poverty_status_individuals|Data-Dictionary#census_poverty_status_individuals-table]]
* [[census_race|Data-Dictionary#census_race-table]]
* [[census_total_population|Data-Dictionary#census_total_population]]
* [[fma_api_rollup|Data-Dictionary#fma_api_rollup]]


## Data

### inctimes table

Description: Logs of times at which a particular responder achieves a particular stage of an incident.

#### inctimes_id (primary key)

Type: integer

Description: A unique ID for the timestamp.

#### incident_ID (foreign key to [[incident|Data-Dictionary#incident-table]])

Type: integer

Description: ID for the incident to which the timestamp relates.

#### responder_id (foreign key to [[responder|Data-Dictionary#responder-table]])

Type: integer

Description: ID for the responder to which the timestamp relates (null is for the Bureau of Emergency Communications, or BOEC).

#### timedesc_id (foreign key to [[timedesc|Data-Dictionary#timedesc-table]])

Type: integer

Description: ID for the stage of the incident to which the timestamp relates.

#### realtime

Type: timestamp without time zone

Description: The time at which the responder achieves the stage of an incident.

Values: E.g. `2014-09-22 08:33:03`

~~

### incident table

Description: Location, time, responder, and nature information about each incident.

#### incident_id (primary key)

Type: integer

Description: A unique ID for the incident.

#### alarmlevel_id (foreign key to [[alarmlevel|Data-Dictionary#alarmlevel-table]])

Type: integer

Description: Urgency of the incident

Values: 1 - 10 (2 - 4, almost always 2 in practice; probably not useful)

#### mutualaid_id (foreign key to [[mutualaid|Data-Dictionary#mutualaid-table]])

Type: integer

Description: ID for description of aid relationship with external agencies

Values: 0 - 2

#### fmarespcomp

Type: character varying (6)

Description: Label for the responsible Fire Management Area (FMA).

Values: various numbers, `OF`, `XXXX`, `UNK`, `N/A`

#### fireblock

Type: character varying (6)

Description: Label for the block on which the incident took place.

Values: mostly 4-digit numbers, some with added letters, `RO`, `PDX`, etc.

#### neighborassoc

Type: character varying (18)

Description: An abbreviation of the neighborhood in which the incident took place.

Values: Mostly 5-letter abbreviations, `UNKNOWN`, `XXXXX`, `NONE`

#### censustract

Type: character varying (6)

Description: A label for the census tract in which the incident took place.

Values: 2- to 5-digit numbers

#### quad

Type: character varying (2)

Description: The quadrant of Portland in which the incident took place.

Values: `N`, `S`, `E`, `W`, `NE`, `NW`, `SE`, `SW`, null

#### streetname

Type: character varying (30)

Description: Name of the street on which the incident took place.

Values: null, `BURNSIDE`, `DIVISION`, `STARK`

#### streettype

Type: character varying (4)

Description: Type of street on which the incident took place.

Values: `AV`, `ST`, `BLVD`

#### quad2, streetname2, streettype2

Description: same as quad, streetname, and streettype.

#### county

Type: character varying (30)

Description: County in which the incident took place.

#### city

Type: character varying (30)

Description: City in which the incident took place.

#### state

Type: character varying (2)

Description: State in which the incident took place.

Values: `OR`, null, `WA`

#### zip

Type: character varying (9)

Description: Zip code in which the incident took place.

Values: 5-digit zip codes, null, `999999999`

#### incdate

Type: date

Description: The date on which the incident was received/initiated.

Values: E.g. `2015-07-02`

#### typenaturecode_id (foreign key to [[typenaturecode|Data-Dictionary#typenaturecode-table]])

Type: integer

Description: ID for the description and category of the reported nature or type of incident.

#### incsitfoundprm_id (foreign key to [[incsitfound|Data-Dictionary#incsitfound-table]])

Type: integer

Description: ID for the description of the type of incident found by responders.

~~

### alarmlevel table

Description: Information on the definitions of various alarm levels (not likely useful).

#### alarmlevel_id (primary key)

Type: integer

Description: A unique ID for the alarm level.

#### description

Type: character varying (50)

Description: Seems like it was supposed to be a description of the urgency of the incident.

Values: 0 - 9

#### id_911

Type: character varying (1)

Description: 

Values: 0 - 9

~~

### mutualaid table

Description: Gives definitions for the type of aid given to or received from external agencies.

#### mutualaid_id (primary key)

Type: integer

Description: A unique ID for the type of aid.

#### description

Type: character varying (50)

Description: What type of aid took place from PF&R's perspective.

Values: `NO MUTUAL AID`, `MUTUAL AID GIVEN`, `MUTUAL AID RECEIVED`

#### inactive

Type: integer

Description: An empty field.

Values: null

#### nfirs

Type: character varying (3)

Description: 

Values: `N`, 3, 1

~~

### typenaturecode table

Description: An account of the nearly 500 types of incidents that can be dispatched to PF&R.

#### typenaturecode_id (primary key)

Type: integer

Description: A unique ID for the type of incident.

#### description

Type: character varying (50)

Description: A description of the incident type.

Values: E.g. `APARTMENT/MULT DWELLING FIRE`

#### id_911

Type: character varying (8)

Description: 

Values: `AFIRE`

#### category

Type: integer

Description: 

Values: 0 - 15

#### nemsis

Type: character varying (4)

Description: 

Values: E.g. `-25`

~~

### incsitfound table

Description: Information about the nature of an incident as reported by the responders.

#### incsitfound_id (primary key)

Type: integer

Description: A unique ID for the incident type.

#### incsitfoundsub_id (foreign key to [[incsitfoundsub|Data-Dictionary#incsitfoundsub-table]])

Type: integer

Description: ID of the sub type of the incident type.

#### description

Type: character varying (50)

Description: A description of the incident type.

Values: E.g. `BUILDING FIRE`

#### statecode

Type: character varying (3)

Description: 

Values: 3-digit numbers, null

#### sortorder

Type: integer

Description: 

Values: 0 - 12, 100

#### inactive

Type: integer

Description: 

Values: 0, 1, null

#### nfirs

Type: character varying (3)

Description: 

Values: 3-digit numbers, `UUU`

~~

### incsitfoundsub table

Description: Information on a mid-level subgrouping of incident types.

#### incsitfoundsub_id (primary key)

Type: integer

Description: A unique ID for each incident sub-type.

#### incsitfoundclass_id (foreign key to [[incsitfoundclass|Data-Dictionary#incsitfoundclass-table]])

Type: integer

Description: ID of the class of incident sub-type.

#### description

Type: character varying (50)

Description: A description of the incident sub-type.

Values: E.g. `STRUCTURE FIRE`

#### sortorder

Type: integer

Description: 

Values: 0

~~

### incsitfoundclass table

Description: Information on the highest-level grouping of incident types.

#### incsitfoundclass_id (primary key)

Type: integer

Description: A unique ID for the incident type class.

#### description

Type: character varying (50)

Description: A description of the class of incident types.

Values: E.g. `FIRE/EXPLOSION`

#### sortorder

Type: integer

Description:

Values: 0

~~

### responder table

Description: Information about the responders, their incident order, and the urgency with which they responded.

#### incident_id (primary key, foreign key to [[inctimes|Data-Dictionary#inctimes-table]])

Type: integer

Description: A unique ID for the incident.

#### responder_id (primary key)

Type: integer

Description: The order in which the responder arrived to the incident.  May not be consistently so.

Values: positive integers

#### responderunit_id (foreign key to [[responderunit|Data-Dictionary#responderunit-table]])

Type: integer

Description: ID for the description of the responder.

#### codetosc

Type: integer

Description: (Code to Scene) The urgency with which the responder traveled to the incident.

Values: 1 (no lights/sirens, but with haste), 3 (lights/sirens), null (at traffic speed)

~~

### responderunit table

Description: Information on the types of responders available.

#### responderunit_id (primary key)

Type: integer

Description: A unique ID for the responder unit.

#### description

Type: character varying (50)

Description: A brief label for the responder unit.  [link to Mark's document]

Values: E.g. `AU40`

#### id_911

Type: character varying (6)

Description: 

Values: E.g. `AU40`

#### station_id (foreign key to [[station|Data-Dictionary#station-table]])

Type: integer

Description: ID for the station that serves as the unit's home base.

#### translateto

Type: character varying (50)

Description: 

Values: `E40`

#### agency_id (foreign key to [[agency|Data-Dictionary#agency-table]])

Type: integer

Description: ID for the agency to which the unit belongs.

#### process

Type: integer

Description: 

Values: 0, 1, null

#### versaterm

Type: character varying (10)

Description: 

Values: E.g. `HC121`

~~

### station table

Description: Information on the stations of PF&R.

#### station_id (primary key)

Type: integer

Description: A unique ID for the station.

#### description

Type: character varying (50)

Description: A brief code only sometimes more descriptive than an integer.

Values: 1 - 45, `C103`

~~

### agency table

Description: Informations on the agencies that could respond to an incident.

#### agency_id (primary key)

Type: integer

Description: A unique ID for the agency.

#### description

Type: character varying (50)

Description: The agency's name.

Values: `PORTLAND FIRE & RESCUE`

#### statecode

Type: character varying (4)

Description: 

Values: 4-digit numbers

~~

### timedesc table

Description: Information about the stages of an incident that have times logged.

#### timedesc_id (primary key)

Type: integer

Description: A unique ID for the stage.

#### description

Type: character varying (50)

Description: A name for the stage.

Values: E.g. `Dispatched`

#### id_911

Type: character varying (6)

Description:

Values: `DISP`

~~

### fblocks table

Description: fire block shapes and attributes

#### FID (primary key)

Type: integer

Description: A unique ID for each row. "FID" is technically a relic from the table's previous state as a shapefile. 

#### Shape

Type: Shape?

Description: Holds the geometry information. 

Values: Mostly 4 digit numbers. Some have a suffix (e.g. 0264R)

#### FMA (foreign key to [[FMA|Data-Dictionary#incident-table]])

Type: integer

Description: The code for a Fire Management Area

Values: 2 digit numbers 01-31

#### resp_zone (foreign key to [[fireblock|Data-Dictionary#incident-table]])

Type: string

Description: The code for the fire blocks

Values: Mostly 4-digit numbers. Several have an "R" suffix. (e.g. 0103, 1060, 0201R)

#### JURISDICT 

Type: string

Description: Jurisdiction. Not sure exactly what this is. Those with the RP make up the majority of Portland. RX's are in the river or near airport. RA covers the airport. 

Values:

RX = location where the Port of Portland (RA) will respond in tandem with either Portland Fire (RP) or Gresham Fire (RG), depending on the location.
RP = Resource Portland, Portland Fire
RG = Resource Gresham, Gresham Fire
RA = Resource Airport, Port of Portland Fire
RC = Resource Corbett, Corbett Volunteer Fire
RS = Resource Sauvie, Sauvie Island Volunteer Fire
RO = Resource Other, services provided by another agency besides those listed above


#### DIST_GROUP

Type: string

Description:  District Group. Also not positive what this is. FP is all of Portland (except the PDX). FG are the fireblocks that cross into Gresham. FA are fireblocks covering the PDX). 

Values: 

FP = Fire Portland, used by the dispatchers for status screen and incident monitoring
FG = Fire Gresham, (same reason)
FA = Fire Airport, (same reason)
FC = Fire Corbett, (same reason)
FS = Fire Sauvie, (same reason)

#### Notes

Type: string 

Description: The fire engine run order for each fire block. Engine number separated by a single space. 

Values: E.g. `31 73 74 71 72 7 30 75 29 76 2 11 19 149 12 25 9 28 13`

~~

### fma_shapes table

Description: fire management area shapefiles

#### fma (primary key)

Type: integer

Description: Type: integer

Description: The code for a Fire Management Area

Values: 2 digit numbers 01-31 

#### geom

Type: Shapefile

Description: Holds the geometry information. 

Values: polygon data type

~~
### fcb_proportion table

Description: Lookup table of all census block group to fire block intersections, and corresponding overlap ratios. Can be used to convert census block group metrics to fire blocks by using weighted average by area.

#### c_block

Type: character varying (12)

Description: [GEOID](https://www.census.gov/geo/reference/geoidentifiers.html) for corresponding census block group of the intersection

Values: E.g. '410050201001', '410050203032', '410050203041'


#### fire_block

Type: numeric(10,0)

Description: corresponding fire block number of the intersection

Values: E.g. 205, 206, 355, 470

#### overlap_cbg

Type: double precision

Description: ratio of the area of the intersection to the area of the corresponding total census block group

Values: E.g. 0.00233701646799795, 0.214993979567242, 3.03812277270939e-06

#### overlap_fb

Type: double precision

Description: ratio of the area of the intersection to the area of the corresponding total fire block 

Values: E.g. 0.0110861186003617, 1, 0.15531391574072

~~

### fmac_proportion table

Description: Lookup table of all census block group to fire management are intersections, and corresponding overlap ratios. Can be used to convert census block group metrics to fire management areas by using weighted average by area.

#### c_block

Type: character varying (12)

Description: [GEOID](https://www.census.gov/geo/reference/geoidentifiers.html) for corresponding census block group of the intersection

Values: E.g. '410050201001', '410050203032', '410050203041'


#### fma

Type: character varying (2)

Description: corresponding fire management area of the intersection

Values: 1-31

#### overlap_cbg

Type: double precision

Description: ratio of the area of the intersection to the area of the corresponding total census block group

Values: E.g. 0.00233701646799795, 0.214993979567242, 3.03812277270939e-06, 1

#### overlap_fmac

Type: double precision

Description: ratio of the area of the intersection to the area of the corresponding total fma

Values: E.g. 0.0652354415462964, 0.577474558356363, 0.000152756087330549

~~ 

### census_educational_attainment table

Description: ACS census block group data on EDUCATIONAL ATTAINMENT FOR THE POPULATION 25 YEARS AND OVER (Table [B15003](https://factfinder.census.gov/faces/affhelp/jsf/pages/metadata.xhtml?lang=en&type=table&id=table.en.ACS_15_5YR_B15003#main_content)), 28 columns

#### id

Type: character varying (21)

Description: Long form FIPS GEOID of census block group (includes country)

Values: E.g. 1500000US410510001001


#### id2

Type: character varying (12)

Description: census block group GEOID (standard abbreviated form)

Values: E.g. 410510001001

#### geography

Type: character varying (60)

Description: description of block group #, census tract #, county, and state of the geography

Values: "Block Group 1, Census Tract 1, Multnomah County, Oregon"

#### total

Type: integer

Description: number of individuals in the block group sample

Values: E.g 501

#### no_school_completed, nursery_school, kindergarten, first_grade, etc.

Type: integer

Description: number of individuals in each education grouping (highest level of educational attainment achieved)

Values: E.g 501

~~ 

### census_food_stamps table

Description: ACS census block group data on RECEIPT OF FOOD STAMPS/SNAP IN THE PAST 12 MONTHS BY DISABILITY STATUS FOR HOUSEHOLDS (Table [B22010](https://factfinder.census.gov/faces/affhelp/jsf/pages/metadata.xhtml?lang=en&type=table&id=table.en.ACS_15_5YR_B22010#main_content)), 10 columns

#### id

Type: character varying (21)

Description: Long form FIPS GEOID of census block group (includes country)

Values: E.g. 1500000US410510001001


#### id2

Type: character varying (12)

Description: census block group GEOID (standard abbreviated form)

Values: E.g. 410510001001

#### geography

Type: character varying (60)

Description: description of block group #, census tract #, county, and state of the geography

Values: "Block Group 1, Census Tract 1, Multnomah County, Oregon"

#### total

Type: integer

Description: number of households in the block group sample

Values: E.g 501

#### hh_rec_fs

Type: integer

Description: number of households that received Food Stamps/SNAP in the past 12 months

Values: E.g 501

#### hh_rec_fs_omo_w_disability

Type: integer

Description: number of households that received Food Stamps/SNAP in the past 12 months, households with 1 or more persons with a disability

Values: E.g 501

#### hh_rec_fs_no_disability

Type: integer

Description: number of households that received Food Stamps/SNAP in the past 12 months, households with no persons with a disability

Values: E.g 501

#### hh_dn_rec_fs

Type: integer

Description: Household that did not receive Food Stamps/SNAP in the past 12 months

Values: E.g 501

#### hh_dn_rec_fs_omo_w_disability

Type: integer

Description: Household that did not receive Food Stamps/SNAP in the past 12 months, households with 1 or more persons with a disability

Values: E.g 501

#### hh_dn_rec_fs_no_disability

Type: integer

Description: Household that did not receive Food Stamps/SNAP in the past 12 months, households with no persons with a disability

Values: E.g 501

~~ 

### census_geographical_mobility table

Description: ACS census block group data on GEOGRAPHICAL MOBILITY IN THE PAST YEAR FOR CURRENT RESIDENCE--METROPOLITAN STATISTICAL AREA LEVEL IN THE UNITED STATES (Population 1 year and over living in a Metropolitan Statistical Area in the United States)  (Table [B07201](https://factfinder.census.gov/faces/affhelp/jsf/pages/metadata.xhtml?lang=en&type=table&id=table.en.ACS_15_5YR_B07201#main_content)), 17 columns

#### id

Type: character varying (21)

Description: Long form FIPS GEOID of census block group (includes country)

Values: E.g. 1500000US410510001001


#### id2

Type: character varying (12)

Description: census block group GEOID (standard abbreviated form)

Values: E.g. 410510001001

#### geography

Type: character varying (60)

Description: description of block group #, census tract #, county, and state of the geography

Values: "Block Group 1, Census Tract 1, Multnomah County, Oregon"

#### total

Type: integer

Description: number of individuals in the block group sample

Values: E.g 501

#### same_house_one_yr, diff_house_us_one_yr, diff_house_us_one_yr_same_metro, etc.

Type: integer

Description: number of households in each yearly income bucket

Values: E.g 501

~~ 

### census_health_insurance table

Description: ACS census block group data on TYPES OF HEALTH INSURANCE COVERAGE (db table is an aggregated version of the original ACS table; it does not distinguish between different age groups and only indicates whether an individual has insurance or not  (Table [B27010](https://factfinder.census.gov/faces/affhelp/jsf/pages/metadata.xhtml?lang=en&type=table&id=table.en.ACS_15_5YR_B27010#main_content)), 5 columns

#### id

Type: character varying (21)

Description: Long form FIPS GEOID of census block group (includes country)

Values: E.g. 1500000US410510001001


#### id2

Type: character varying (12)

Description: census block group GEOID (standard abbreviated form)

Values: E.g. 410510001001

#### geography

Type: character varying (60)

Description: description of block group #, census tract #, county, and state of the geography

Values: "Block Group 1, Census Tract 1, Multnomah County, Oregon"

#### total

Type: integer

Description: number of individuals in the block group sample

Values: E.g 501

#### with_health_insurance, no_health_insurance etc.

Type: integer

Description: number of individuals in each insurance status group

Values: E.g 501

~~ 

### census_household_income table

Description: ACS census block group data on HOUSEHOLD INCOME IN THE PAST 12 MONTHS (IN 2015 INFLATION-ADJUSTED DOLLARS) (Table [B19001](https://factfinder.census.gov/faces/tableservices/jsf/pages/productview.xhtml?pid=ACS_05_EST_B19001&prodType=table)), 20 columns

#### id

Type: character varying (21)

Description: Long form FIPS GEOID of census block group (includes country)

Values: E.g. 1500000US410510001001


#### id2

Type: character varying (12)

Description: census block group GEOID (standard abbreviated form)

Values: E.g. 410510001001

#### geography

Type: character varying (60)

Description: description of block group #, census tract #, county, and state of the geography

Values: "Block Group 1, Census Tract 1, Multnomah County, Oregon"

#### estimate_total

Type: integer

Description: number of households in the block group sample

Values: E.g 501

#### total_less_than_10000, total_10000_to_14999, total_15000_to_19999, etc.

Type: integer

Description: number of households in each yearly income bucket

Values: E.g 501

~~ 

### census_household_language table

Description: ACS census block group data on HOUSEHOLD LANGUAGE BY HOUSEHOLD LIMITED ENGLISH SPEAKING STATUS (Table [B16002](https://factfinder.census.gov/faces/tableservices/jsf/pages/productview.xhtml?pid=ACS_15_5YR_B16002&prodType=table)), 17 columns

#### id

Type: character varying (21)

Description: Long form FIPS GEOID of census block group (includes country)

Values: E.g. 1500000US410510001001


#### id2

Type: character varying (12)

Description: census block group GEOID (standard abbreviated form)

Values: E.g. 410510001001

#### geography

Type: character varying (60)

Description: description of block group #, census tract #, county, and state of the geography

Values: "Block Group 1, Census Tract 1, Multnomah County, Oregon"

#### estimate_total

Type: integer

Description: number of households in the block group sample

Values: E.g 501

#### english_only, spanish _total, spanish_lesh, spanish_notlesh, etc. 

Type: integer

Description: number of households for each language group classification **(note: lesh = limited english speaking household, notlesh = not a limited english speaking household.**

Values: E.g 501

~~

### census_households_65plus table

Description: ACS census block group data on HOUSEHOLDS BY PRESENCE OF PEOPLE 65 YEARS AND OVER, HOUSEHOLD SIZE AND HOUSEHOLD TYPE ([Table B11007](https://factfinder.census.gov/faces/tableservices/jsf/pages/productview.xhtml?pid=ACS_15_5YR_B11007&prodType=table)), 14 columns

#### id

Type: character varying (21)

Description: Long form FIPS GEOID of census block group (includes country)

Values: E.g. 1500000US410510001001


#### id2

Type: character varying (12)

Description: census block group GEOID (standard abbreviated form)

Values: E.g. 410510001001

#### geography

Type: character varying (60)

Description: description of block group #, census tract #, county, and state of the geography

Values: "Block Group 1, Census Tract 1, Multnomah County, Oregon"

#### totals

Type: integer

Description: number of households in the block group sample

Values: E.g 501

#### oneplus_people_65plus

Type: integer

Description: Households with one or more people 65 years and over

Values: E.g 501

#### one_or_more_people_65plus_1_person

Type: integer

Description: Households with one or more people 65 years and over, 1-person household

Values: E.g 501

#### oneplus_people_65plus_2plus_person

Type: integer

Description: Households with one or more people 65 years and over, 2-or-more-person household

Values: E.g 501

#### oneplus_people_65plus_2plus_person_family

Type: integer

Description: Households with one or more people 65 years and over, 2-or-more-person household, family household

Values: E.g 501

#### oneplus_people_65plus_2plus_person_nonfamily

Type: integer

Description: Households with one or more people 65 years and over, 2-or-more-person household, non-family household

Values: E.g 501

#### no_people_65plus

Type: integer

Description: Households with no people 65 years and over

Values: E.g 501

#### no_people_65plus_1_person

Type: integer

Description: Households with no people 65 years and over, 1-person households

Values: E.g 501

#### no_people_65plus_2plus_person

Type: integer

Description: Households with no people 65 years and over, 2-or-more-person household

Values: E.g 501

#### no_people_65plus_2plus_person_family

Type: integer

Description: Households with no people 65 years and over, 2-or-more-person household, family households

Values: E.g 501


#### no_people_65plus_2plus_person_nonfamily

Type: integer

Description: Households with no people 65 years and over, 2-or-more-person household, non-family households

Values: E.g 501

~~

### census_housing_tenure table

Description: ACS census block group data on housing unit TENURE ([Table B25003](https://factfinder.census.gov/faces/tableservices/jsf/pages/productview.xhtml?pid=ACS_15_5YR_B25003&prodType=table)), 6 columns

#### id

Type: character varying (21)

Description: Long form FIPS GEOID of census block group (includes country)

Values: E.g. 1500000US410510001001


#### id2

Type: character varying (12)

Description: census block group GEOID (standard abbreviated form)

Values: E.g. 410510001001

#### geography

Type: character varying (60)

Description: description of block group #, census tract #, county, and state of the geography

Values: "Block Group 1, Census Tract 1, Multnomah County, Oregon"

#### estimate_total_households

Type: integer

Description: number of housing units in census block group sample

Values: E.g 501

#### estimate_total_owner_occupied

Type: integer

Description: number of owner-occupied housing units

Values: E.g 501

#### estimate_total_renter_occupied

Type: integer

Description: number of renter-occupied housing units

Values: E.g 501

~~

### census_household_median_income table

Description: ACS census block group data on MEDIAN HOUSEHOLD INCOME IN THE PAST 12 MONTHS (IN 2015 INFLATION-ADJUSTED DOLLARS) ([TABLE B19013](https://factfinder.census.gov/faces/tableservices/jsf/pages/productview.xhtml?pid=ACS_15_5YR_B19013&prodType=table)), 4 columns

#### id

Type: character varying (21)

Description: Long form FIPS GEOID of census block group (includes country)

Values: E.g. 1500000US410510001001


#### id2

Type: character varying (12)

Description: census block group GEOID (standard abbreviated form)

Values: E.g. 410510001001

#### geography

Type: character varying (60)

Description: description of block group #, census tract #, county, and state of the geography

Values: "Block Group 1, Census Tract 1, Multnomah County, Oregon"

#### estimate_total_households

Type: integer

Description: number of housing units in census block group sample

Values: E.g 501

#### estimate_median_household_income

Type: integer

Description: median household income for the census block group

Values: E.g 501

~~

### census_poverty_status_individuals table

Description: ACS census block group data on POVERTY STATUS OF INDIVIDUALS IN THE PAST 12 MONTHS BY LIVING ARRANGEMENT ([TABLE B17021](https://factfinder.census.gov/faces/affhelp/jsf/pages/metadata.xhtml?lang=en&type=table&id=table.en.ACS_15_5YR_B17021#main_content)), 6 columns

#### id

Type: character varying (21)

Description: Long form FIPS GEOID of census block group (includes country)

Values: E.g. 1500000US410510001001


#### id2

Type: character varying (12)

Description: census block group GEOID (standard abbreviated form)

Values: E.g. 410510001001

#### geography

Type: character varying (60)

Description: description of block group #, census tract #, county, and state of the geography

Values: "Block Group 1, Census Tract 1, Multnomah County, Oregon"

#### estimate_total

Type: integer

Description: total number of individuals sampled within census block group

Values: E.g 501

#### total_below, total_above

Type: integer

Description: number of individuals within poverty status group (above poverty line or below poverty line)

Values: E.g 501

~~

### census_race table

Description: ACS census block group data on RACE ([TABLE B02001](https://factfinder.census.gov/faces/tableservices/jsf/pages/productview.xhtml?pid=ACS_15_5YR_B02001&prodType=table)), 13 columns

#### id

Type: character varying (21)

Description: Long form FIPS GEOID of census block group (includes country)

Values: E.g. 1500000US410510001001


#### id2

Type: character varying (12)

Description: census block group GEOID (standard abbreviated form)

Values: E.g. 410510001001

#### geography

Type: character varying (60)

Description: description of block group #, census tract #, county, and state of the geography

Values: "Block Group 1, Census Tract 1, Multnomah County, Oregon"

#### total

Type: integer

Description: total number of individuals in census block group sample

Values: E.g 501

#### white_alone, black_alone, american_indian_alaska_native_alone, asian_alone, etc.

Type: integer

Description: number of individuals within each race classification in census block group sample

Values: E.g 501

~~

### census_total_population table

Description: ACS census block group data on TOTAL POPULATION ([TABLE B01003](https://factfinder.census.gov/faces/tableservices/jsf/pages/productview.xhtml?pid=ACS_15_5YR_B01003&prodType=table)), 4 columns

#### id

Type: character varying (21)

Description: Long form FIPS GEOID of census block group (includes country)

Values: E.g. 1500000US410510001001


#### id2

Type: character varying (12)

Description: census block group GEOID (standard abbreviated form)

Values: E.g. 410510001001

#### geography

Type: character varying (60)

Description: description of block group #, census tract #, county, and state of the geography

Values: "Block Group 1, Census Tract 1, Multnomah County, Oregon"

#### total

Type: integer

Description: total number of individuals in census block group sample

Values: E.g 501

#### estimate_total

Type: integer

Description: total number of individuals in census block group sample

Values: E.g 501

~~

### fma_api_rollup table

Description: Summary table to serve demographic and response time rollup stats to API

#### fma (primary key)

Type: character varying (2)

Description: PF&R fire management area

Values: E.g 01, 19, 21

#### fma_population_total

Type: integer

Description: population estimate of the fma 

Values: E.g 7333, 15268

#### percent_owner_occ_hh

Type: double precision

Description: estimated % of households that are owner occupied within FMA

Values: E.g .2145605

#### percent_renter_occ_hh

Type: double precision

Description: estimated % of households that are renter occupied within FMA

Values: E.g .2145605

#### median_hh_income

Type: integer

Description: estimate of fma median household income

Values: E.g 31171, 137883

#### percent_w_hinsurance

Type: double precision

Description: estimated % of individuals with health insurance within FMA

Values: E.g .2145605

#### percent_wo_hinsurance

Type: double precision

Description: estimated % of individuals without health insurance within FMA

Values: E.g .2145605


#### percent_college_grad_or_higher

Type: double precision

Description: estimated % of individuals with at least a college degree (including graduate and professional degrees)

Values: E.g .2145605


#### percent_rec_fs

Type: double precision

Description: estimated % of individuals within FMA receiving food stamps/SNAP

Values: E.g .2145605

#### percent_total_lesh

Type: double precision

Description: estimated % of households within FMA that are LIMITED ENGLISH SPEAKING HOUSEHOLDS

Values: E.g .2145605

#### percent_total_lesh

Type: double precision

Description: estimated % of households within FMA that are LIMITED ENGLISH SPEAKING HOUSEHOLDS

Values: E.g .2145605

#### percent_non_white

Type: double precision

Description: estimated % of individuals within FMA that non-white (race classification)

Values: E.g .2145605

#### percent_below_pov

Type: double precision

Description: estimated % of individuals within FMA that are below poverty level

Values: E.g .2145605

#### percent_member_65plus

Type: double precision

Description: estimated % of households within FMA that have at least one member aged 65 years or older

Values: E.g .2145605

#### percent_diff_area

Type: double precision

Description: estimated % of individuals within FMA that were living outside of PDX metro area one year ago 

Values: E.g .2145605

#### median_response_time

Type: double precision

Description: median response time for FMA

Values: E.g 4.6166666667

#### ave_weekly_incidents

Type: double precision

Description: the average number of incidents per week for FMA

Values: E.g 513, 152