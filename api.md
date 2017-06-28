This page describes the Fresh Data web api used to search for occurrences, subscribe to notifications and list all active searches.

# /occurrences

Retrieve a list of occurrences and associated properties that match specific criteria. 

 query param name | required | example | description
--- | --- | --- | ---
uuid | yes | ```4e072f4b-4275-5f8c-983d-5ef7d88e1568``` | a uuid version type 5 representing the occurrence criteria 
taxonSelector | yes if uuid is missing | ```Aves|Insecta``` | pipe delimited list of latin taxon names of any rank
wktString | yes if uuid is missing | ```POLYGON ((-72.1 41.4, -72.1 43.1, -69.9 43.1, -69.9 41.4, -72.1 41.4))``` | geospatial selection criteria expressed by a [well-known text](https://en.wikipedia.org/wiki/Well-known_text) (wkt) shape 
traitSelector | no | ```source == idigbio string|eventDate < 2015 datetime``` | pipe delimited list of selection criteria such as eventDate and source with syntax ```[trait name] [operator] [value] [value type]```. 
addedBefore | no | ```2016-01-01``` | include only occurrences that were first added to fresh data _before_ this [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date
addedAfter | no | ```2015-01-02``` | include only occurrences that were first added to fresh data _after_ this [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date. 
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
addedBefore | no | ```2016-01-01``` | include only occurrences that were first added to fresh data _before_ this [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date
addedAfter | no | ```2015-01-02``` | include only occurrences that were first added to fresh data _after_ this [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date. 
limit | no | ```20``` | maximum amount of occurrences to be returned

Example:

Get 2 monitored occurrences provided by GBIF: [/monitoredOccurrences.tsv?limit=2&source=gbif](http://api.effechecka.org/monitoredOccurrences.tsv?limit=2&source=gbif)

sample response:

```tsv 
occurrenceId
"0001ba39-4ba4-4053-8ea5-1184ec7901c3"
"0015eb87-59b4-4923-9de0-72dea27e0966"
```

# http://editors.eol.org/FreshData/monitors.php

Returns list of available monitors (aka active searches). 

| query param name | required | comments
--- | --- | ---
uuid | no | id uniquely representing query params e.g. ```653727f3-3da8-5062-b2f8-94948687afff```
source | no | include only monitors that include occurrence id from this source; id must be provided also
id | no | include only monitors that include this occurrence id from specified source; source must be provided also

Examples:

List all published monitors: [http://editors.eol.org/FreshData/monitors.php](http://editors.eol.org/FreshData/monitors.php)

example response:
```json
[{
  "selector": {
            "taxonSelector": "",
            "wktString": "POLYGON ((-76.6900634765625 38.77978137804918, -76.640625 38.91240739487225, -77.19268798828125 39.34916646551957, -77.4810791015625 39.11301365149975, -77.32040405273436 39.052784883296624, -77.54150390625 38.85682013474361, -77.22152709960938 38.65870536210694, -77.19818115234375 38.62008939987629, -77.07046508789061 38.61257832462118, -76.89468383789062 38.649053322140226, -76.74774169921875 38.62116234642254, -76.74156188964844 38.561321083266414, -76.68113708496092 38.541720956040386, -76.6900634765625 38.77978137804918))",
            "traitSelector": "",
            "uuid": "653727f3-3da8-5062-b2f8-94948687afff",
            "Title": "Invader Detectives DC",
            "Description": "This query is for all biota in the DC metropolitan area and several surrounding counties. It will be filtered through a list removing native and naturalized taxa, to detect potential new invasive species.",
            "URL": "",
            "Training_materials": "",
            "Contact": ""
        },
        "status": "ready",
        "recordCount": 2800218
    },
{
        "selector": {
            "taxonSelector": "Fratercula arctica|Ardenna gravis|Puffinus puffinus|Morus bassanus|Lagenorhynchus acutus|Halichoerus grypus|Cystophora cristata|Eubalaena glacialis|Hyperoodon ampullatus|Lagenorhynchus albirostris|Alca torda",
            "wktString": "GEOMETRYCOLLECTION(POLYGON ((-175.78125 32.54681317351514, -175.78125 66.51326044311185, -135.703125 61.938950426660604, -121.640625 52.908902047770255, -117.7734375 32.71, -175.78125 32.54681317351514)),POLYGON ((116.71874999999999 32.71, 130.78125 47.517200697839414, 137.109375 63.548552232036414, 150.46875 62.59334083012024, 165.9375 63.860035895395306, 175.78125 66.51326044311185, 175.78125 33.137551192346145, 116.71874999999999 32.71)))",
            "traitSelector": "",
            "uuid": "f8c0dbd2-ffe2-5ffd-ad0a-3065c4d14577",
            "Title": "Atlantic seabirds and whales lost in the Pacific",
            "Description": "Accelerated loss of sea ice in the Arctic is opening routes connecting the Atlantic and Pacific Oceans for longer periods each year. These changes may increase the ease and frequency with which marine birds and mammals move between the Pacific and Atlantic Ocean basins. Indeed, recent observations of birds and mammals suggest these movements have intensified recently. As the Pacific and Atlantic Oceans reconnect, we will face challenges to marine ecosystem conservation. This is also a great opportunity to examine the ecological and evolutionary consequences of these new migrations in real time. To understand these changes and implement effective conservation, we need to better model the rate of dispersal and the possible consequences. For that, we need data! You can help by watching out for, photographing and reporting these Atlantic species in the Pacific: \n\nBirds: Atlantic puffin, Great shearwater, Manx shearwater, Northern gannet, Razorbill. \nMammals: Atlantic white-sided dolphin, Grey seal, Hooded seal, North Atlantic right whale, Northern bottlenose whale, White-beaked dolphin.  \n\nSome of these animals may have closely related look-alikes. Don't be afraid to post them! The iNaturalist community can help, if you provide a few informative photos, and you can use a more general label like \"Seal\" or \"Puffin\" if you're not sure of the species.",
            "URL": "https:\/\/www.sciencenews.org\/article\/arctic-passageways-let-species-mingle",
            "Training_materials": "http:\/\/eol.org\/collections\/130563",
            "Contact": "Sea McKeon"
        },
        "status": "ready",
        "recordCount": 2715
    },
...
]
```

Select a single monitor by search parameters or uuid: [http://editors.eol.org/FreshData/monitors.php?uuid=653727f3-3da8-5062-b2f8-94948687afff](http://editors.eol.org/FreshData/monitors.php?uuid=653727f3-3da8-5062-b2f8-94948687afff)

sample response:
```{
    "selector": {
        "taxonSelector": "",
        "wktString": "POLYGON ((-76.6900634765625 38.77978137804918, -76.640625 38.91240739487225, -77.19268798828125 39.34916646551957, -77.4810791015625 39.11301365149975, -77.32040405273436 39.052784883296624, -77.54150390625 38.85682013474361, -77.22152709960938 38.65870536210694, -77.19818115234375 38.62008939987629, -77.07046508789061 38.61257832462118, -76.89468383789062 38.649053322140226, -76.74774169921875 38.62116234642254, -76.74156188964844 38.561321083266414, -76.68113708496092 38.541720956040386, -76.6900634765625 38.77978137804918))",
        "traitSelector": "",
        "uuid": "653727f3-3da8-5062-b2f8-94948687afff",
        "Title": "Invader Detectives DC",
        "Description": "This query is for all biota in the DC metropolitan area and several surrounding counties. It will be filtered through a list removing native and naturalized taxa, to detect potential new invasive species.",
        "URL": "",
        "Training_materials": "",
        "Contact": ""
    },
    "status": "ready",
    "recordCount": 2800218
}
```


Example: find monitors that include occurrence id ```http://www.inaturalist.org/observations/142322``` from inaturalist [http://editors.eol.org/FreshData/monitors.php?source=inaturalist&id=http://www.inaturalist.org/observations/142322](http://editors.eol.org/FreshData/monitors.php?source=inaturalist&id=http://www.inaturalist.org/observations/142322)

sample response:
```json
[
    {
        "taxonSelector": "",
        "wktString": "GEOMETRYCOLLECTION(POLYGON ((-72.147216796875 41.492120839687786, -72.147216796875 43.11702412135048, -69.949951171875 43.11702412135048, -69.949951171875 41.492120839687786, -72.147216796875 41.492120839687786)),POLYGON ((-73.54248046875 45.042478050891546, -71.35620117187498 45.07352060670971, -71.35620117187498 45.07352060670971, -71.466064453125 44.457309801319305, -71.466064453125 44.457309801319305, -71.905517578125 44.20583500104184, -71.905517578125 44.20583500104184, -72.366943359375 43.15710884095329, -72.366943359375 43.15710884095329, -72.432861328125 42.65012181368022, -72.432861328125 42.65012181368022, -73.388671875 42.71473218539458, -73.597412109375 44.10336537791152, -73.575439453125 44.933696389694674, -73.575439453125 44.933696389694674, -73.54248046875 45.042478050891546)))",
        "traitSelector": "",
        "uuid": "69eb3a5b-fc49-5155-b5f1-ecee4b9c274f",
        "Title": "",
        "Description": "",
        "URL": "",
        "Training_materials": "",
        "Contact": ""
    },
    {
        "taxonSelector": "",
        "wktString": "GEOMETRYCOLLECTION(POLYGON ((-72.147216796875 41.492120839687786, -72.147216796875 43.11702412135048, -69.949951171875 43.11702412135048, -69.949951171875 41.492120839687786, -72.147216796875 41.492120839687786)),POLYGON ((-73.54248046875 45.042478050891546, -71.35620117187499 45.07352060670971, -71.35620117187499 45.07352060670971, -71.466064453125 44.457309801319305, -71.466064453125 44.457309801319305, -71.905517578125 44.20583500104184, -71.905517578125 44.20583500104184, -72.366943359375 43.15710884095329, -72.366943359375 43.15710884095329, -72.432861328125 42.65012181368022, -72.432861328125 42.65012181368022, -73.388671875 42.71473218539458, -73.597412109375 44.10336537791152, -73.575439453125 44.933696389694674, -73.575439453125 44.933696389694674, -73.54248046875 45.042478050891546)))",
        "traitSelector": "",
        "uuid": "e202e5f8-c42f-55cb-8df4-62fa1adf1d79",
        "Title": "",
        "Description": "",
        "URL": "",
        "Training_materials": "",
        "Contact": ""
    },
    {
        "taxonSelector": "Anas|Anura",
        "wktString": "POLYGON ((-72.147216796875 41.492120839687786, -72.147216796875 43.11702412135048, -69.949951171875 43.11702412135048, -69.949951171875 41.492120839687786, -72.147216796875 41.492120839687786))",
        "traitSelector": "",
        "uuid": "06ac07ec-7d99-521b-a768-04ab6013ab27",
        "Title": "",
        "Description": "",
        "URL": "",
        "Training_materials": "",
        "Contact": ""
    },

...
]

```

# /subscribe
(subscribe is no longer supported as of June 2017)

# /unsubscribe
(subscribe is no longer supported as of June 2017)

# /view

Shows a web page with information related to the selected occurrence search. 

 query param name | required | example | description
--- | --- | --- | ---
uuid | yes, overrides taxon, wkt and trait selectors
taxonSelector | yes, only if uuid not present
wktString | yes, only if uuid not present
traitSelector | no
addedBefore | no | ```2016-01-01``` | include only occurrences that were first added to fresh data _before_ this [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date
addedAfter | no | ```2015-01-02``` | include only occurrences that were first added to fresh data _after_ this [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date. 

Example:

Displays a webpage for occurrences related to birds (Aves) and insects (Insecta) in and around the Boston Area. [/view?uuid=fde214ae-b44c-53df-8838-14d55bba8d4a](http://api.effechecka.org/view?uuid=fde214ae-b44c-53df-8838-14d55bba8d4a)

# /notify
Notifies relevant subscribers of a specific monitor if there is at least one occurrence record matching the criteria. 

query param name | required | example | description
--- | --- | --- | ---
uuid | yes, overrides taxon, wkt and trait selectors
taxonSelector | yes, only if uuid not present
wktString | yes, only if uuid not present
traitSelector | no
addedBefore | no | ```2016-01-01``` | include only occurrences that were first added to fresh data _before_ this [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date
addedAfter | no | ```2015-01-02``` | include only occurrences that were first added to fresh data _after_ this [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date. 
