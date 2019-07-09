|Metric|Description|Calculation approach|
|---|---|---|
|Visits|Non-unique pageviews excluding scrapers, bots etc. Repeated hits are counted.|Count of rows where type='pageview'|
|Visitors|Activity in a 10-minute window in which which repeated pageviews are counted as unique.|Count of rows where type='pageview' and newsession='true'|
|Engagements|Total non-unique engagements, including repeated engagements in the same session|Number of distinct values of ‘Visitortoken’ where type='event'|
|Click-throughs|Visitors that clicked-through at least once|Number of distinct values of ‘Visitortoken’ where type='event' and eventcategory='service'|
|Click-through rate|Click-through rate excludes content links. Percentage of click-throughs against the number of visitors.|Click-throughs / visitors (excluding visitors to content links) * 100|