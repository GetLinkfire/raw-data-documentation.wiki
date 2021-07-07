
In order to protect user privacy, Linkfire does not receive event-by-event data for Apple Music, and only events that an be grouped together in more than 10 are made visible. More details on our general documentation of Apple Music data in linkfire, 
e.g. our [help center article](https://help.linkfire.com/hc/en-us/articles/360010330159-Apple-Music-Streaming-Insights).

### Dimensions and Groups

To allow insights as detailed as possible with above restrictions, Apple and Linkfire make use of non-disjoint sets describing the data, meaning any event can be counted multiple times. 

> _Example: a country-wide number is given although we already have numbers for cities, because some cities' visitors might be less than 10 and not appear on city-detail level, but are still counted on country level_.

Technically speaking, Linkfire receives Apple Music data as result of a `grouping sets` operation.

For each row the `date` and the `GroupedBy` field together describe which dimensions were grouped an counted by. `GroupedBy` lists combinations of the fields         
* `LinkId`
* `ChannelId`
* `ActivityId`
* `ProductId`
* `Country`
* `City`
* `FlagIntended`

Other dimensions are not listed in this field, because their values are derived from the listed ones.

Dimensions that are _rolled up_, i.e. not part of the grouping, have the value `__ALL_ITEMS__`.


### Metrics
The metrics are `LFEntries` and `Plays`, measuring how many events took place that share the same values for the dimensions.

### Beware: 
* Other than linkfire raw data, each row describes a larger set of events that share the same dimensional values 
* The metrics for grouping sets that have a hierarchical ordering do rarely add up. 
> _Example: the number of plays for a country (`GroupedBy` includes Country and not City) is usually higher than the sum of plays for all  Cities (`Groupedby` includes both)._ 

### Fields
Data|Description|Example
---|---|---
ActivityId|Activity ID (string) added by the marketer to the link. Max 50 characters.|eveningpromotion, giveaway|
BoardId|UUID of the board the visited link is in.|a1c50793-2c2a-4809-ae23-3204a4584cad|
BoardName|Title of the board | My Board|
ChannelCode|Two letter code for the channel used | FB, EM
ChannelId|UUID of the marketing channel used by the marketer.|d8b8bb4f-4c47-11e6-9fd0-066c3e7a8751|
ChannelName|The name of the marketing channel used by the marketer when promoting the link.|Instagram, YouTube Description, F
ChannelType|The category of the marketing channel used by the marketer when promoting the link.|Owned, Paid, Original|
City|Name of visitor's city as decoded from IP using Maxmind GeoIP.|Copenhagen|
Country| Two letter code of visitor's country as decoded from IP using Maxmind GeoIP.|Denmark|
CountryCity|`Country`:`City`| "DK:Copenhagen"
Date|The UTC date | "2020-12-24"
FlagIntended| Indicating if a direct or indirect product was played | True
GroupedBy| list of original dimension that was grouped by | "Linkid, Intended, Channelid, Productid"
GroupingLabel|Short name for "GroupedBy" | "by_Link",·
LFEntries| [metric] Number of entries from linkfire registered by AM | |
LinkId|UUID of the visited link.|13591d85-bd99-469a-812d-4088d6320a91|
LinkIsrc| ISRCs of the item played [A bug. To be changed to: ISRC of the link content] |['~~USBSR0930647~~'] |
LinkScanningSource| Depending on _linkscanningtype_, a URL,ISRC,UPC or bandsintown reference |https://open.spotify.com/track/
LinkScanningType|The type of source used when creating the link. |URL |
LinkTitle| Title of the link| "Check My New Song" |
Linkupc| [currently not populated] UPC of the link content ||
LinkUrl| The URL of the link.|artist.lnk.to/album|
Plays| [metric] count of plays in AM | 758 |
ProductArtist| Name of the Artist of the item played in AM |"Elvis Presley"|
ProductId| AM Product Id of the item played||
ProductName| Name of the Product played in AM||
ProductType| Type of the Product played in AM||

### Apple Music Grouping Rules
Metric/Aggregation|Aggregation type|Condition
---|---|---
Streams / link total|Sum of ‘Totalplays’|where Groupinglabel='by_Link_total'|
Direct streams / link total|Sum of ‘Playsintended’|where Groupinglabel='by_Link'|
Indirect streams / link total|Sum of ‘Playsother’|where Groupinglabel='by_Link'|
Streams by product|Sum of ‘Totalplays’|where Groupinglabel='by_Product' grouped by ‘Productname’|
Streams by country|Sum of ‘Totalplays’|where Groupinglabel='by_Country' grouped by ‘Country’|
Direct streams by country|Sum of ‘Playsintended’|where Groupinglabel='by_Country' grouped by ‘Country’|
Indirect streams by country|Sum of ‘Playsother’|where Groupinglabel='by_Country' grouped by ‘Country’|
Streams by city|Sum of ‘Totalplays’|where Groupinglabel='by_City' grouped by ‘Country, City’|
Direct streams by city|Sum of ‘Playsintended’|where Groupinglabel='by_City' grouped by ‘Country, City’|
Indirect streams by city|Sum of ‘Playsother’|where Groupinglabel='by_City' grouped by ‘Country, City’|
Streams by channel|Sum of ‘Totalplays’|where Groupedby='ChannelId,FlagIntended,LinkId' grouped by ‘Channelid’|
Direct streams by channel|Sum of ‘Playsintended’|where Groupedby='ChannelId,FlagIntended,LinkId' grouped by ‘Channelid’|
Indirect streams by channel|Sum of ‘Playsother’|where Groupedby='ChannelId,FlagIntended,LinkId' grouped by ‘Channelid’|
Streams by activity id|Sum of ‘Totalplays’|where Groupedby='ActivityId,ChannelId,FlagIntended,LinkId' grouped by ‘Channelid, Activityid’|
Direct streams by activity id|Sum of ‘Playsintended’|where Groupedby='ActivityId,ChannelId,FlagIntended,LinkId' grouped by ‘Channelid, Activityid’|
Indirect streams by activity id|Sum of ‘Playsother’|where Groupedby='ActivityId,ChannelId,FlagIntended,LinkId' grouped by ‘Channelid, Activityid’|