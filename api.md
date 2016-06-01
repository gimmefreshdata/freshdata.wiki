This page describes the Fresh Data web api used to search for occurrences, subscribe to notifications and list all active searches.

# /occurrences

Retrieve a list of occurrences and associated properties that match specific criteria. 

 query param name | required | example | description
--- | --- | --- | ---
taxonSelector | yes | ```Aves|Insecta``` | pipe delimited list of latin taxon names of any rank 
wktString | yes | ```POLYGON ((-72.1 41.4, -72.1 43.1, -69.9 43.1, -69.9 41.4, -72.1 41.4))``` | geospatial selection criteria expressed by a [well-known text](https://en.wikipedia.org/wiki/Well-known_text) (wkt) shape 
addedBefore | no | ```2016-01-01``` | defines date _before_ which occurrences were first added to fresh data expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) encoded date time
addedAfter | no | ```2015-01-02``` | defines date _after_ which occurrences were first added to fresh data expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) encoded date time
limit | yes | ```20``` | maximum amount of occurrences to be returned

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

# /monitoredOccurrences.csv

Returns the list of occurrence ids for specified source that has at least one monitor associated with it.

 query param name | required | example | description
--- | --- | --- | ---
source | yes | ```gbif``` | provide the name of a source (e.g. gbif, idigbio) for the monitored occurrences.
addedBefore | no | ```2016-01-01``` | defines date _before_ which occurrences were first added to fresh data expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) encoded date time
addedAfter | no | ```2015-01-02``` | defines date _after_ which occurrences were first added to fresh data expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) encoded date time
limit | no | ```20``` | maximum amount of occurrences to be returned

Example:

Get 2 occurrences of birds (Aves) or insects (Insecta) in the Boston area: [/monitoredOccurrences.csv?limit=10&source=gbif))](http://apihack-c18.idigbio.org/monitoredOccurrences.csv?limit=10&source=gbif)

sample response:

```csv 
occurrenceId
"00001AAC-4351-4EEF-87C6-9B81491EA47F"
"00004D8F-E879-445C-8A1E-0B860E5F9A45"
"00007DEB-DEE7-4985-99AC-9407EE3ED554"
"000088F1-B06A-4FD2-890D-31FDDC9B0072"
"00009092-4B3A-4B92-9017-8010285A6746"
"0000B812-46E4-4695-9968-91E9270F644F"
"0000c5a2-91e0-4cd2-8f57-5db641f7683a"
"0000ccc9-5c70-4c6c-b411-f48a0b86556f"
"0000dbf3-bd00-4705-af78-08d88d4db967"
"00010544-5D28-4A0B-B9E7-82E9DD78CF1E"
```

# /monitors

Returns list of available monitors (aka active searches). 

| query param name | required | comments
--- | --- | ---
taxonSelector | no | when taxonSelector is provided, wktString must be provided also
wktString | no |
traitSelector | no |
source | no | include only monitors that include occurrence id from this source
id | no | include only monitors that include this occurrence id from specified source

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

Select a single monitor by search parameters : [/monitors?taxonSelector=Aves%2CInsecta&wktString=POLYGON%20((-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786))](http://apihack-c18.idigbio.org/monitors?taxonSelector=Aves%2CInsecta&wktString=POLYGON%20((-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786)))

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

# /monitorsForOccurrence

Select monitors that include an occurrence record from specified source with specified id.

| query param name | required | comments
--- | --- | ---
source | yes | 
id | yes | 

Example: find monitors that include occurrence id ```00001AAC-4351-4EEF-87C6-9B81491EA47F``` from gbif [/monitorsForOccurrence?source=gbif&id=00001AAC-4351-4EEF-87C6-9B81491EA47F](http://apihack-c18.idigbio.org/monitorsForOccurrence?source=gbif&id=00001AAC-4351-4EEF-87C6-9B81491EA47F)

sample response:
```json
[{
  "taxonSelector": "Animalia|Insecta",
  "wktString": "ENVELOPE(-150,-50,40,10)",
  "traitSelector": ""
}, {
  "taxonSelector": "Animalia|Insecta",
  "wktString": "POLYGON ((-150 10, -150 40, -50 40, -50 10, -150 10))",
  "traitSelector": ""
}]
```

# /subscribe

Subscribe to a specific monitor / search. Once you subscribe, you'll get a confirmation message. Also, you'll be notified whenever new occurrences have been added and there's occurrences associated with the provided selector and first added criteria. Note that email addresses are supported using the ```mailto:foo@bar``` url syntax. In addition, webhooks are supported to push notification to url-endpoints e.g. ```http://some.host/updateNow```, where the webhook can provide the selectors in the form of query parameters. For ```mailto:``` urls, a human readable email is sent. When subscribing to search with taxonSelector X, wktString Y and traitSelector X using a webhooks, a http get request is made using the scheme: ```[provided endpoint]?taxonSelector=X&wktString=Y&traitSelector=Z```.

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