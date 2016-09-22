This page describes the Fresh Data web api used to search for occurrences, subscribe to notifications and list all active searches.

# /occurrences

Retrieve a list of occurrences and associated properties that match specific criteria. 

 query param name | required | example | description
--- | --- | --- | ---
uuid | yes | ```4e072f4b-4275-5f8c-983d-5ef7d88e1568``` | a uuid version type 5 representing the occurrence criteria 
taxonSelector | yes if uuid is missing | ```Aves|Insecta``` | pipe delimited list of latin taxon names of any rank
wktString | yes if uuid is missing | ```POLYGON ((-72.1 41.4, -72.1 43.1, -69.9 43.1, -69.9 41.4, -72.1 41.4))``` | geospatial selection criteria expressed by a [well-known text](https://en.wikipedia.org/wiki/Well-known_text) (wkt) shape 
traitSelector | no | ```source == idigbio string|eventDate < 2015 datetime``` | pipe delimited list of selection criteria such as eventDate and source with syntax ```[trait name] [operator] [value] [value type]```. 
addedBefore | no | ```2016-01-01``` | defines date _before_ which occurrences were first added to fresh data expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) encoded date time
addedAfter | no | ```2015-01-02``` | defines date _after_ which occurrences were first added to fresh data expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) encoded date time
limit | yes | ```20``` | maximum amount of occurrences to be returned

Example: 

Get 2 occurrences of sharks and rays (Elasmobranchii) in the Gulf of Mexico: [/occurrences?limit=2&taxonSelector=Elasmobranchii&traitSelector=&wktString=POLYGON((-98.98681640625 21.207458730482653, -98.98681640625 30.41078179084589, -81.71630859375 30.41078179084589, -81.71630859375 21.207458730482653, -98.98681640625 21.207458730482653))](http://api.effechecka.org/occurrences?limit=2&taxonSelector=Elasmobranchii&traitSelector=&wktString=POLYGON((-98.98681640625 21.207458730482653, -98.98681640625 30.41078179084589, -81.71630859375 30.41078179084589, -81.71630859375 21.207458730482653, -98.98681640625 21.207458730482653)))

or [/occurrences?limit=2&uuid=93ac6418-e1a7-5697-a117-fd8ef9453826](http://api.effechecka.org/occurrences?limit=2&uuid=93ac6418-e1a7-5697-a117-fd8ef9453826)

sample response:
```json
{
  "selector": {
    "taxonSelector": "Elasmobranchii",
    "wktString": "POLYGON((-98.98681640625 21.207458730482653, -98.98681640625 30.41078179084589, -81.71630859375 30.41078179084589, -81.71630859375 21.207458730482653, -98.98681640625 21.207458730482653))",
    "traitSelector": ""
  },
  "status": "ready",
  "items": [{
    "source": "idigbio",
    "lng": -84.73166666,
    "added": 1433203200000,
    "id": "0073C6D0-B71A-4343-B1FC-3CF969D48B29",
    "taxon": "||Elasmobranchii|Squaliformes|Squalidae|Squalus|asper|Squalidae Squalus asper",
    "end": 521769600000,
    "start": 521769600000,
    "lat": 26.285
  }, {
    "source": "idigbio",
    "lng": -82.54861111,
    "added": 1433203200000,
    "id": "00EFDCF1-F007-492F-97A7-433817130C69",
    "taxon": "||Elasmobranchii|Carchariniformes|Carcharhinidae|Carcharhinus|perezi|Carcharhinidae Carcharhinus perezi",
    "end": 793929600000,
    "start": 793929600000,
    "lat": 24.4141666667
  }]
}
```
# /occurrences.tsv

same as ```/occurrences```, only returns streaming tsv file instead of json. Query parameters is ```limit``` optional.

Example:

Get 2 occurrences of sharks and rays (Elasmobranchii) in the Gulf of Mexico: [/occurrences.tsv?limit=2&uuid=93ac6418-e1a7-5697-a117-fd8ef9453826](http://api.effechecka.org/occurrences.tsv?limit=2&uuid=93ac6418-e1a7-5697-a117-fd8ef9453826)

sample response:

```tsv 
taxon name	taxon path	lat	lng	eventStartDate	occurrenceId	firstAddedDate	source
Squalidae Squalus asper	||Elasmobranchii|Squaliformes|Squalidae|Squalus|asper|Squalidae Squalus asper	26.285	-84.73166666	1986-07-15T00:00:00.000Z	0073C6D0-B71A-4343-B1FC-3CF969D48B29	2015-06-02T00:00:00.000Z	idigbio
Carcharhinidae Carcharhinus perezi	||Elasmobranchii|Carchariniformes|Carcharhinidae|Carcharhinus|perezi|Carcharhinidae Carcharhinus perezi	24.41416667	-82.54861111	1995-02-28T00:00:00.000Z	00EFDCF1-F007-492F-97A7-433817130C69	2015-06-02T00:00:00.000Z	idigbio
```

# /monitoredOccurrences.tsv

Returns the list of occurrence ids for specified source that has at least one monitor associated with it.

 query param name | required | example | description
--- | --- | --- | ---
source | yes | ```gbif``` | provide the name of a source (e.g. gbif, idigbio) for the monitored occurrences.
addedBefore | no | ```2016-01-01``` | defines date _before_ which occurrences were first added to fresh data expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) encoded date time
addedAfter | no | ```2015-01-02``` | defines date _after_ which occurrences were first added to fresh data expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) encoded date time
limit | no | ```20``` | maximum amount of occurrences to be returned

Example:

Get 2 monitored occurrences provided by GBIF: [/monitoredOccurrences.tsv?limit=2&source=gbif](http://api.effechecka.org/monitoredOccurrences.tsv?limit=2&source=gbif)

sample response:

```tsv 
occurrenceId
"0001ba39-4ba4-4053-8ea5-1184ec7901c3"
"0015eb87-59b4-4923-9de0-72dea27e0966"
```

# /monitors

Returns list of available monitors (aka active searches). 

| query param name | required | comments
--- | --- | ---
uuid | no | id uniquely representing query params e.g. ```4e072f4b-4275-5f8c-983d-5ef7d88e1568```
taxonSelector | no | when taxonSelector is provided, wktString must be provided also
wktString | no |
traitSelector | no |
source | no | include only monitors that include occurrence id from this source
id | no | include only monitors that include this occurrence id from specified source

Example:

List all monitors / active searches: [/monitors](http://api.effechecka.org/monitors)

example response:
```json
[{
  "selector": {
    "taxonSelector": "Junonia coenia",
    "wktString": "POLYGON ((-121.8408203870058 33.92899132423595, -121.8408203870058 36.21257814683064, -118.72070319950582 36.21257814683064, -118.72070319950582 33.92899132423595, -121.8408203870058 33.92899132423595))",
    "traitSelector": "",
    "uuid": "2fc272bb-6d4a-58bb-b44b-b2448848d0a3"
  },
  "status": "ready",
  "recordCount": 46
}, {
  "selector": {
    "taxonSelector": "Junonia coenia",
    "wktString": "POLYGON ((-121.8408203870058 33.92899132423595, -121.8408203870058 36.21257814683064, -119.300537109375 35.9157474194997, -118.72070319950582 33.92899132423595, -121.8408203870058 33.92899132423595))",
    "traitSelector": "",
    "uuid": "f17df5e2-4da1-5e9b-8ed5-ba178956233c"
  },
  "status": "ready",
  "recordCount": 41
}]
```

Select a single monitor by search parameters or uuid: [/monitors?uuid=93ac6418-e1a7-5697-a117-fd8ef9453826](http://api.effechecka.org/monitors?uuid=93ac6418-e1a7-5697-a117-fd8ef9453826)

sample response:
```json
{
  "selector": {
    "taxonSelector": "Elasmobranchii",
    "wktString": "POLYGON ((-98.98681640625 21.207458730482653, -98.98681640625 30.41078179084589, -81.71630859375 30.41078179084589, -81.71630859375 21.207458730482653, -98.98681640625 21.207458730482653))",
    "traitSelector": "",
    "uuid": "93ac6418-e1a7-5697-a117-fd8ef9453826"
  },
  "status": "ready",
  "recordCount": 2544
}
```


Example: find monitors that include occurrence id ```http://www.inaturalist.org/observations/142322``` from inaturalist [/monitors?source=inaturalist&id=http://www.inaturalist.org/observations/142322](http://api.effechecka.org/monitors?source=inaturalist&id=http://www.inaturalist.org/observations/142322)

sample response:
```json
[{
  "taxonSelector": "Aves|Insecta",
  "wktString": "POLYGON ((-72.147216796875 41.492120839687786, -72.147216796875 43.11702412135048, -69.949951171875 43.11702412135048, -69.949951171875 41.492120839687786, -72.147216796875 41.492120839687786))",
  "traitSelector": "",
  "uuid": "fde214ae-b44c-53df-8838-14d55bba8d4a"
}, {
  "taxonSelector": "Insecta|Anas",
  "wktString": "POLYGON ((-71.89453125 42.431565872579185, -72.147216796875 43.11702412135048, -70.68603515625 42.76314586689494, -71.136474609375 41.86137915587359, -71.89453125 42.431565872579185))",
  "traitSelector": "source == inaturalist string",
  "uuid": "7a7a8ce9-fdc9-56bd-94b0-bb7b82c742ef"
}, {
  "taxonSelector": "Insecta|Anas",
  "wktString": "POLYGON ((-71.89453125 42.431565872579185, -72.147216796875 43.11702412135048, -70.68603515625 42.76314586689494, -71.136474609375 41.86137915587359, -71.89453125 42.431565872579185))",
  "traitSelector": "source == inaturalist string|eventDate < 2013-01-01 datetime|eventDate > 2005-01-01 datetime",
  "uuid": "a4073aba-391d-50c7-87bd-998b6f5b6f33"
}]
```

# /subscribe

Subscribe to a specific monitor / search. Once you subscribe, you'll get a confirmation message. Also, you'll be notified whenever new occurrences have been added and there's occurrences associated with the provided selector and first added criteria. Note that email addresses are supported using the ```mailto:foo@bar``` url syntax. In addition, webhooks are supported to push notification to url-endpoints e.g. ```http://some.host/updateNow```, where the webhook can provide the selectors in the form of query parameters. For ```mailto:``` urls, a human readable email is sent. When subscribing to search with uuid X (or corresponding taxon/trait/wkt parameters) using a webhooks, a http get request is made using the scheme: ```[provided endpoint]?uuid=X``` where X is the uuid of the search that was subscribed to.

| query param name | required 
--- | --- | ---
uuid | yes, overrides taxon, wkt and trait selectors
taxonSelector | yes, only if uuid not present
wktString | yes, only if uuid not present
traitSelector | no
subscriber | yes

Example:

Subscribe the subscriber ```mailto:someEmailAddress``` to receive notifications for birds (Aves) and insects (Insecta) in and around the Boston Area. [/subscribe?uuid=fde214ae-b44c-53df-8838-14d55bba8d4a&subscriber=mailto%3AsomeEmailAddress](http://api.effechecka.org/subscribe?uuid=fde214ae-b44c-53df-8838-14d55bba8d4a&subscriber=mailto%3AsomeEmailAddress)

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

# /view

Shows a web page with information related to the selected occurrence search. 

| query param name | required | description
--- | --- | ---
uuid | yes, overrides taxon, wkt and trait selectors
taxonSelector | yes, only if uuid not present
wktString | yes, only if uuid not present
traitSelector | no
addedBefore | no | ```2016-01-01``` | defines date _before_ which occurrences were first added to fresh data expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) encoded date time
addedAfter | no | ```2015-01-02``` | defines date _after_ which occurrences were first added to fresh data expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) encoded date time

Example:

Displays a webpage for occurrences related to birds (Aves) and insects (Insecta) in and around the Boston Area. [/view?uuid=fde214ae-b44c-53df-8838-14d55bba8d4a](http://api.effechecka.org/view?uuid=fde214ae-b44c-53df-8838-14d55bba8d4a)

# /notify
Notifies relevant subscribers of a specific monitor if there's any occurrences available matching the criteria. 

query param name | required | example | description
--- | --- | --- | ---
uuid | yes, overrides taxon, wkt and trait selectors
taxonSelector | yes, only if uuid not present
wktString | yes, only if uuid not present
traitSelector | no
addedBefore | no | ```2016-01-01``` | defines date _before_ which occurrences were first added to fresh data expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) encoded date time
addedAfter | no | ```2015-01-02``` | defines date _after_ which occurrences were first added to fresh data expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) encoded date time
