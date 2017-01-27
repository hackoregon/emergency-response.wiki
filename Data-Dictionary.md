# Portland Fire and Rescue Data Dictionary

A description of the data contained in the schema received from PF&R.

**Source:** PF&R Access database uploaded to the team Google Drive (for now)

## Schema

* [[incident|Data-Dictionary#incident-table]]
  * inctimes
    * responder
      * responderunit
        * station
        * agency
    * timedesc
  * alarmlevel
  * mutualaid
  * typenaturecode
  * incsitfound
    * incsitfoundsub
      * incsitfoundclass

## Data

### incident table

#### incident_id (primary key)

type: integer

description: A unique ID for the incident.

#### alarmlevel_id (foreign key to alarmlevel)

type: integer

description: Urgency of the incident (9 is least urgent)

values: 0 - 9

#### mutualaid_id (foreign key to mutualaid)

type: integer

description: ID for description of aid relationship with external units/district

values: 0 - 2

#### fmarespcomp

type: character varying (6)

description: Label for the responsible Fire Management Area (FMA).

values: various numbers, `OF`, `XXXX`, `UNK`, `N/A`

#### fireblock

type: character varying (6)

description: Label for the block on which the incident took place.

values: mostly 4-digit numbers, some with added letters, `RO`, `PDX`, etc.

#### neighborassoc

type: character varying (18)

description: An abbreviation of the neighborhood in which the incident took place.

values: Mostly 5-letter abbreviations, `UNKNOWN`, `XXXXX`, `NONE`

#### censustract

type: character varying (6)

description: A label for the census tract in which the incident took place.

values: 2- to 5-digit numbers

#### quad

type: character varying (2)

description: The quadrant of Portland in which the incident took place.

values: `N`, `S`, `E`, `W`, `NE`, `NW`, `SE`, `SW`, null

#### streetname

type: character varying (30)

description: Name of the street on which the incident took place.

values: null, `BURNSIDE`, `DIVISION`, `STARK`

#### streettype

type: character varying (4)

description: Type of street on which the incident took place.

values: `AV`, `ST`, `BLVD`

#### quad2, streetname2, streettype2

description: same as quad, streetname, and streettype.

#### county

type: character varying (30)

description: County in which the incident took place.

#### city

type: character varying (30)

description: City in which the incident took place.

#### state

type: character varying (2)

description: State in which the incident took place.

values: `OR`, null, `WA`

#### zip

type: character varying (9)

description: Zip code in which the incident took place.

values: 5-digit zip codes, null, `999999999`

#### incdate

type: date

description: The date on which the incident was received/initiated.

values: E.g. `2015-07-02`

#### typenaturecode_id (foreign key to typenaturecode)

type: integer

description: ID for the description and category of the reported nature or type of incident.

#### incsitfoundprim_id (foreign key to incsitfound)

type: integer

description: ID for the description of the type of incident found by responders.