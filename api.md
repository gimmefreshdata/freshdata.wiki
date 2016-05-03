This page describes the Fresh Data web api used to search for occurrences, subscribe to notifications and list all active searches.

# /occurrences

Retrieve a list of occurrences and associated properties that match specific criteria. 

 query param name | required | example | description
--- | --- | --- | ---
taxonSelector | yes | ```Aves|Insecta``` | pipe delimited list of latin taxon names of any rank 
wktString | yes | ```POLYGON%20((-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786))``` | geospatial selection criteria expressed by a [well-known text](https://en.wikipedia.org/wiki/Well-known_text) (wkt) shape 
addedBefore | no | ```2016-01-01``` | defines date _before_ which occurrences were first added to fresh data expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) encoded date time
addedAfter | no | ```2015-01-02``` | defines date _after_ which occurrences were first added to fresh data expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) encoded date time
limit | yes | 20 | maximum amount of occurrences to be returned

Example: 

Get 2 occurrences of birds (Aves) or insects (Insecta) in the Boston area: [/occurrences?limit=2&taxonSelector=Aves%2CInsecta&wktString=POLYGON%20((-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786))](http://apihack-c18.idigbio.org/occurrences?limit=2&taxonSelector=Aves%2CInsecta&wktString=POLYGON%20((-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786)))

sample response:
```json
{
  "selector": {
    "taxonSelector": "Aves,Insecta",
    "wktString": "POLYGON ((-72.147216796875 41.492120839687786, -72.147216796875 43.11702412135048, -69.949951171875 43.11702412135048, -69.949951171875 41.492120839687786, -72.147216796875 41.492120839687786))",
    "traitSelector": ""
  },
  "status": "ready",
  "items": [{
    "source": "idigbio",
    "lng": -71.3703,
    "added": 1433203200000,
    "id": "001099ba-1ab2-4998-82bf-63e428b1f7e8",
    "taxon": "Animalia|Arthropoda|Insecta|Hemiptera|Corixidae|Sigara|signata|Sigara signata",
    "end": -1679961600000,
    "start": -1679961600000,
    "lat": 42.2389
  }, {
    "source": "idigbio",
    "lng": -71.9522,
    "added": 1433203200000,
    "id": "0843e6e6-5ef6-4fe9-bceb-3a6656fe7ff5",
    "taxon": "Animalia|Arthropoda|Insecta|Hymenoptera|Apidae|Xylocopa|splendidula|Xylocopa (Schoenherria) splendidula",
    "end": -301708800000,
    "start": -301708800000,
    "lat": 42.8706
  }
]
```
# /occurrences.csv

same as ```/occurrences```, only returns streaming csv file instead of json. Query parameters is ```limit``` optional.

Example:

Get 2 occurrences of birds (Aves) or insects (Insecta) in the Boston area: [/occurrences.csv?limit=2&taxonSelector=Aves%2CInsecta&wktString=POLYGON%20((-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786))](http://apihack-c18.idigbio.org/occurrences.csv?limit=2&taxonSelector=Aves%2CInsecta&wktString=POLYGON%20((-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786)))

sample response:

```csv 
taxon name,taxon path,lat,lng,eventStartDate,occurrenceId,firstAddedDate,source
"Sigara signata","Animalia|Arthropoda|Insecta|Hemiptera|Corixidae|Sigara|signata|Sigara signata",42.2389,-71.3703,1916-10-07T00:00:00.000Z,"001099ba-1ab2-4998-82bf-63e428b1f7e8",2015-06-02T00:00:00.000Z,"idigbio"
"Xylocopa (Schoenherria) splendidula","Animalia|Arthropoda|Insecta|Hymenoptera|Apidae|Xylocopa|splendidula|Xylocopa (Schoenherria) splendidula",42.8706,-71.9522,1960-06-10T00:00:00.000Z,"0843e6e6-5ef6-4fe9-bceb-3a6656fe7ff5",2015-06-02T00:00:00.000Z,"idigbio"
```

# /monitors

Returns list of monitors (aka active searches) that have been made. 

| query param name | required 
--- | --- | ---
taxonSelector | no 
wktString | no
traitSelector | no 
limit | no 

Example:

List all monitors / active searches: [/monitors](http://apihack-c18.idigbio.org/monitors)

example response:
```json
[{
  "selector": {
    "taxonSelector": "Sparisoma viride",
    "wktString": "POLYGON ((-97.998046875 18.618484196835762, -97.998046875 30.650515180832475, -82.3974609375 30.650515180832475, -82.3974609375 18.618484196835762, -97.998046875 18.618484196835762))",
    "traitSelector": ""
  },
  "status": "ready",
  "recordCount": 6
}, {
  "selector": {
    "taxonSelector": "Insecta",
    "wktString": "POLYGON ((-77.54287719726562 38.59755381474309, -77.54287719726562 39.1833042481843, -76.55960083007812 39.1833042481843, -76.55960083007812 38.59755381474309, -77.54287719726562 38.59755381474309))",
    "traitSelector": ""
  },
  "status": "ready",
  "recordCount": 7122
}]
```

Select a single monitor / active searches : [/monitors?taxonSelector=Aves%2CInsecta&wktString=POLYGON%20((-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786))](http://apihack-c18.idigbio.org/monitors?taxonSelector=Aves%2CInsecta&wktString=POLYGON%20((-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786)))

sample response:
```json
{
  "selector": {
    "taxonSelector": "Aves|Insecta",
    "wktString": "POLYGON ((-72.147216796875 41.492120839687786, -72.147216796875 43.11702412135048, -69.949951171875 43.11702412135048, -69.949951171875 41.492120839687786, -72.147216796875 41.492120839687786))",
    "traitSelector": ""
  },
  "status": "ready",
  "recordCount": 4502246
}
```

[/monitors](http://apihack-c18.idigbio.org/monitors?limit=2&taxonSelector=Aves%2CInsecta&wktString=POLYGON%20((-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786)))


# /subscribe

Subscribe to a specific monitor / search. Once you subscribe, you'll get a confirmation message. Also, you'll be notified whenever new occurrences have been added and there's occurrences associated with the provided selector and first added criteria. Note that while currently only email addresses are supported using the ```mailto:foo@bar``` url syntax, webhooks can be supported to push notification to url-endpoints e.g. ```http://some.host/updateNow```, where the webhook can provide the selectors in the form of query parameters.

| query param name | required 
--- | --- | ---
taxonSelector | yes
wktString | yes
traitSelector | no 
subscriber | yes

Example:

Subscribe the subscriber ```mailto:someEmailAddress``` to receive notifications for birds (Aves) and insects (Insecta) in and around the Boston Area. [/subscribe?taxonSelector=Aves%2CInsecta&wktString=POLYGON%20((-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786))&subscriber=mailto%3AsomeEmailAddress](http://apihack-c18.idigbio.org/subscribe?taxonSelector=Aves%2CInsecta&wktString=POLYGON%20((-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786))&subscriber=mailto%3AsomeEmailAddress)

sample response:
```
subscribed [mailto:foo@bar]
```

# /unsubscribe

Same as ```/subscribe``` only to undo the subscription. Also, a confirmation message is sent.

sample response:
```
unsubscribed [mailto:foo@bar]
```