### Location and Building Numbers

When creating a spreadsheet from your data you may see the following error:

`There are premises that are missing location/building number(s)`

The location/premises and building data on ACORD forms is glued together using references. On the ACORD 125 and ACORD 823 each premises requires a location number and a building number, `LOC #` and `BLD #` respectively. On the ACORD 140 each premises requires a premises number and a building number, `PREMISES #` and `BUILDING #` respectively.

Wingman will automatically match the data on the ACORD 125 and ACORD 823 with the more detailed information on the ACORD 140. To do this Wingman requires that the `LOC #` and `BLD #` and the `PREMISES #` and `BUILDING #` are populated.

Please note, some data on an ACORD form may have been left empty. For various reasons Wingman will not delete these records. **In order to avoid the error above please correct the references or delete records that have been left blank.**