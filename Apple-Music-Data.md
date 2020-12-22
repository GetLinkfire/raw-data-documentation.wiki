We also refer to our general documentation of Apple Music data in linkfire, 
e.g. our [help center article](https://help.linkfire.com/hc/en-us/articles/360010330159-Apple-Music-Streaming-Insights).

### Dimensions and Groups

Technically speaking, Linkfire receives Apple Music data as result of a `grouping sets` operation.

For each row the `date` and the `GroupedBy` field together describe which dimensions were grouped by. `GroupedBy` lists combinations of the fields         
* `LinkId`
* `ChannelId`
* `ActivityId`
* `ProductId`
* `Country`
* `City`
* `FlagIntended`

_Example: `LinkId` can be part of `GroupedBy`, but derived information about links (like URL, ISRC, ScanningSource, ...) won't_  

### Metrics
The metrics are `LFEntries` and `Plays`, measuring how many events took place that share the same values for the dimensions.

### Beware: 
* Other than linkfire raw data, each row describes a larger set of events that share the same dimensional values 
* The sets describes by each row are not disjoint.
* The metrics for grouping sets have a hierarchical ordering, do not add up. 

_Example: the number of plays for a country (`GroupedBy` includes Country and not City) is usually higher than the sum of plays for all  Cities (`Groupedby` includes both)._ 

This is a consequence of privacy measures. It also justifies the use of non-disjoint sets, _i.e. why the country-wide number is given although we already have numbers for cities_

Data

Date

LinkId

BoardId

BoardName

ChannelCode

ActivityId

ProductType

ProductArtist

ProductId

ProductName

Country

City

CountryCity

FlagIntended

LFEntries

Plays

GroupedBy

GroupingLabel

ChannelId

ChannelName

ChannelType

LinkIsrc

Linkupc

LinkUrl

LinkTitle

LinkScanningSource

LinkScanningType