This page describes the Fresh Data web api used to search for occurrences and create checklists. This api is used by prototypes available at http://effechecka.org and https://gimmefreshdata.github.io .

* [GET](#get-occurrences) [POST /occurrences](#post-occurrences)
* [GET /occurrences.tsv](#get-occurrencestsv)
* [GET /monitoredOccurrences.tsv](#get-monitoredoccurrencestsv)
* [GET](#get-checklist) [POST /checklist](#post-checklist)
* [GET /checklist.tsv](#get-checklisttsv)
* [GET /monitors.php](#httpeditorseolorgfreshdatamonitorsphp)

On requesting a new checklist or occurrences using this api, a flock of [hamsters (Cricetinae)](http://eol.org/pages/2848590/overview)* go out and search hundreds of millions of records to collect your results. This takes a while, especially when the hamsters are busy. 

This is why the user is presented with the http status code 102 ("Processing"), or 503 ("The server is currently unavailable (because it is overloaded or down for maintenance)") on first receiving a request to build a specific checklist or occurrence list. Once a checklist/occurrence list has been processed and is known to the system, a http status code 200 ("OK") is returned for the same api request along with the requested results. For more information about http status codes, please see https://en.wikipedia.org/wiki/List_of_HTTP_status_codes .

The api user is responsible for checking the availability of the results by checking the result codes of the various api methods. 

(*) The hamsters are currently housed at the Advanced Computing and Information Systems Laboratory at the University of Florida, Gainesville. Please visit http://acis.ufl.edu and http://guoda.bio for more information.
 
# /occurrences
## GET /occurrences
Returns up to 20 occurrences and associated properties that match specified criteria. For retrieving the full dataset, see [[occurrences.tsv|api#occurrencestsv]] endpoint.

 query param name | required | example | description
--- | --- | --- | ---
taxonSelector | yes, if no uuid is provided | ```Aves\|Insecta``` | pipe delimited list of latin taxon names of any rank
wktString | yes, if no uuid is provided | ```POLYGON ((-72.1 41.4, -72.1 43.1, -69.9 43.1, -69.9 41.4, -72.1 41.4))``` | geospatial selection criteria expressed by a [well-known text](https://en.wikipedia.org/wiki/Well-known_text) (wkt) shape 
traitSelector | yes, if no uuid is provided | ```source == idigbio string\|eventDate < 2015 datetime``` | pipe delimited list of selection criteria such as eventDate and source with syntax ```[trait name] [operator] [value] [value type]```. 
uuid | yes, if no selectors are provided | 4cb65bc7-6e8e-5fdf-933f-6b2aca084939 | see [[api#selector uuid]]
addedBefore | no | ```2016-01-01``` | include only occurrences that were first added to fresh data _before_ this [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date
addedAfter | no | ```2015-01-02``` | include only occurrences that were first added to fresh data _after_ this [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date. 

Example: 

Get up to 20 occurrences of sharks and rays (Elasmobranchii) in the Gulf of Mexico: [/occurrences?taxonSelector=Elasmobranchii&wktString=POLYGON%20%28%28-97.822265625%2018.312810846425442%2C%20-97.822265625%2031.05293398570514%2C%20-80.595703125%2031.05293398570514%2C%20-80.595703125%2018.312810846425442%2C%20-97.822265625%2018.312810846425442%29%29](http://api.effechecka.org/occurrences?taxonSelector=Elasmobranchii&wktString=POLYGON%20%28%28-97.822265625%2018.312810846425442%2C%20-97.822265625%2031.05293398570514%2C%20-80.595703125%2031.05293398570514%2C%20-80.595703125%2018.312810846425442%2C%20-97.822265625%2018.312810846425442%29%29), or [/occurrences?uuid=4cb65bc7-6e8e-5fdf-933f-6b2aca084939](http://api.effechecka.org/occurrences?uuid=4cb65bc7-6e8e-5fdf-933f-6b2aca084939).

sample response:
```json
{
  "selector": {
    "uuid": "4cb65bc7-6e8e-5fdf-933f-6b2aca084939",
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
## POST /occurrences
To support large selectors (see https://github.com/gimmefreshdata/freshdata/issues/76), you can also use the http://api.effechecka.org/occurrences endpoint to POST a json like:

```json
{
  "selector": {
    "taxonSelector": "Elasmobranchii",
    "wktString": "POLYGON ((-98.98681640625 21.207458730482653, -98.98681640625 30.41078179084589, -81.71630859375 30.41078179084589, -81.71630859375 21.207458730482653, -98.98681640625 21.207458730482653))",
    "traitSelector": ""
  }
}
```

Example request:

```sh
curl -H "Content-Type: application/json" -X POST -d '{"selector":{"taxonSelector":"Elasmobranchii","wktString":"POLYGON ((-98.98681640625 21.207458730482653, -98.98681640625 30.41078179084589, -81.71630859375 30.41078179084589, -81.71630859375 21.207458730482653, -98.98681640625 21.207458730482653))","traitSelector":""}}' http://api.effechecka.org/occurrences
```

Example response (truncated for clarity):
```json
{
  "selector": {
    "uuid": "93ac6418-e1a7-5697-a117-fd8ef9453826",
    "taxonSelector": "Elasmobranchii",
    "wktString": "POLYGON ((-98.98681640625 21.207458730482653, -98.98681640625 30.41078179084589, -81.71630859375 30.41078179084589, -81.71630859375 21.207458730482653, -98.98681640625 21.207458730482653))",
    "traitSelector": ""
  },
  "status": "ready",
  "items": [
    {
      "source": "gbif",
      "lng": -85.38392,
      "added": 1434412800000,
      "id": "656231AB-3D52-49CE-817B-209006D9C640",
      "taxon": "Animalia|Chordata|Elasmobranchii|Carcharhiniformes|Sphyrnidae|Sphyrna|tiburo|Sphyrna tiburo (Linnaeus, 1758)",
      "end": 643334400000,
      "start": 643334400000,
      "lat": 29.87833
    },
    {
      "source": "gbif",
      "lng": -95.32583,
      "added": 1434412800000,
      "id": "urn:catalog:TCWC:Ichthyology:5826.01",
      "taxon": "Animalia|Chordata|Elasmobranchii|Rajiformes|Myliobatidae|Rhinoptera|bonasus|Rhinoptera bonasus (Mitchill, 1815)",
      "end": 301449600000,
      "start": 301449600000,
      "lat": 28.87611
    }
  ]
}
```



# /occurrences.tsv
## GET /occurrences.tsv
same as ```/occurrences```, only returns streaming tsv file instead of json. Query parameters is ```limit``` optional. If the limit is omitted, all data is returned.

Parameters include those for /occurrences and 

query param name | required | example | description
 --- | --- | --- | ---
limit | no | 2 | limits the number of results. If the limit is not specified, all results are provided 

Example:

Get 2 occurrences of sharks and rays (Elasmobranchii) in the Gulf of Mexico: [/occurrences.tsv?limit=2&taxonSelector=Elasmobranchii&wktString=POLYGON%20%28%28-97.822265625%2018.312810846425442%2C%20-97.822265625%2031.05293398570514%2C%20-80.595703125%2031.05293398570514%2C%20-80.595703125%2018.312810846425442%2C%20-97.822265625%2018.312810846425442%29%29](http://api.effechecka.org/occurrences.tsv?taxonSelector=Elasmobranchii&wktString=POLYGON%20%28%28-97.822265625%2018.312810846425442%2C%20-97.822265625%2031.05293398570514%2C%20-80.595703125%2031.05293398570514%2C%20-80.595703125%2018.312810846425442%2C%20-97.822265625%2018.312810846425442%29%29), or [/occurrences.tsv?limit=2&uuid=4cb65bc7-6e8e-5fdf-933f-6b2aca084939](http://api.effechecka.org/occurrences.tsv?uuid=4cb65bc7-6e8e-5fdf-933f-6b2aca084939).


sample response:

```tsv 
taxon name	taxon path	lat	lng	eventStartDate	occurrenceId	firstAddedDate	source
Squalidae Squalus asper	||Elasmobranchii|Squaliformes|Squalidae|Squalus|asper|Squalidae Squalus asper	26.285	-84.73166666	1986-07-15T00:00:00.000Z	0073C6D0-B71A-4343-B1FC-3CF969D48B29	2015-06-02T00:00:00.000Z	idigbio
Carcharhinidae Carcharhinus perezi	||Elasmobranchii|Carchariniformes|Carcharhinidae|Carcharhinus|perezi|Carcharhinidae Carcharhinus perezi	24.41416667	-82.54861111	1995-02-28T00:00:00.000Z	00EFDCF1-F007-492F-97A7-433817130C69	2015-06-02T00:00:00.000Z	idigbio
```

# /monitoredOccurrences.tsv
## GET /monitoredOccurrences.tsv

Returns the list of occurrence ids for specified source that has at least one monitor associated with it.

 query param name | required | example | description
--- | --- | --- | ---
source | yes | ```gbif``` | provide the name of a source (e.g. gbif, idigbio) for the monitored occurrences.
addedBefore | no | ```2016-01-01``` | include only occurrences that were first added to fresh data _before_ this [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date
addedAfter | no | ```2015-01-02``` | include only occurrences that were first added to fresh data _after_ this [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date. 
limit | no | ```20``` | maximum amount of occurrences to be returned, if no limit is provided, all results are returned.

Example:

Get 2 monitored occurrences provided by GBIF: [/monitoredOccurrences.tsv?limit=2&source=gbif](http://api.effechecka.org/monitoredOccurrences.tsv?limit=2&source=gbif)

sample response:

```tsv 
occurrenceId	monitoruuid
F421BFB4-9FB2-4149-A5FE-A5126288559E	93ac6418-e1a7-5697-a117-fd8ef9453826
1110603984	93ac6418-e1a7-5697-a117-fd8ef9453826
```

# /checklist
## GET /checklist 
Shows up to 20 checklist items (in order of decreasing occurrence frequency) and related properties for specified criteria. Please use [[/checklist.tsv|api#checklist.tsv]] for retrieving all checklist items.

 query param name | required | example | description
--- | --- | --- | ---
taxonSelector | yes | ```Aves\|Insecta``` | pipe delimited list of latin taxon names of any rank
wktString | yes | ```POLYGON ((-72.1 41.4, -72.1 43.1, -69.9 43.1, -69.9 41.4, -72.1 41.4))``` | geospatial selection criteria expressed by a [well-known text](https://en.wikipedia.org/wiki/Well-known_text) (wkt) shape 
traitSelector | no | ```source == idigbio string\|eventDate < 2015 datetime``` | pipe delimited list of selection criteria such as eventDate and source with syntax ```[trait name] [operator] [value] [value type]```. 
uuid | yes, if no selectors are provided | fde214ae-b44c-53df-8838-14d55bba8d4a | see [[api#selector uuid]]

Example of big sharks in the Gulf of Mexico would be something like [/checklist?taxonSelector=Elasmobranchii&traitSelector=bodyMass%20>%2010%20kg&wktString=POLYGON%20%28%28-97.822265625%2018.312810846425442%2C%20-97.822265625%2031.05293398570514%2C%20-80.595703125%2031.05293398570514%2C%20-80.595703125%2018.312810846425442%2C%20-97.822265625%2018.312810846425442%29%29](http://api.effechecka.org/checklist?taxonSelector=Elasmobranchii&traitSelector=bodyMass%20>%2010%20kg&wktString=POLYGON%20%28%28-97.822265625%2018.312810846425442%2C%20-97.822265625%2031.05293398570514%2C%20-80.595703125%2031.05293398570514%2C%20-80.595703125%2018.312810846425442%2C%20-97.822265625%2018.312810846425442%29%29) or, using a uuid [/checklist?uuid=f4187ef2-ffee-5a96-a7cb-3b9544443cca](http://api.effechecka.org/checklist?uuid=f4187ef2-ffee-5a96-a7cb-3b9544443cca)

Example response:

```json
{
  "selector": {
    "uuid": "f4187ef2-ffee-5a96-a7cb-3b9544443cca",
    "taxonSelector": "Elasmobranchii",
    "wktString": "POLYGON ((-97.822265625 18.312810846425442, -97.822265625 31.05293398570514, -80.595703125 31.05293398570514, -80.595703125 18.312810846425442, -97.822265625 18.312810846425442))",
    "traitSelector": "bodyMass > 10 kg"
  },
  "status": "ready",
  "items": [
    {
      "taxon": "Animalia|Chordata|Elasmobranchii|Carcharhiniformes|Carcharhinidae|Carcharhinus|leucas|Carcharhinus leucas (Müller & Henle, 1839)",
      "recordcount": 10422
    },
    {
      "taxon": "Animalia|Chordata|Elasmobranchii|Orectolobiformes|Rhincodontidae|Rhincodon|typus|Rhincodon typus Smith, 1828",
      "recordcount": 524
    }
  ]
}
```

## POST /checklist
To support large selectors (see https://github.com/gimmefreshdata/freshdata/issues/76), you can also use the http://api.effechecka.org/checklist endpoint to POST a json like:

```json 
{
  "selector": {
    "taxonSelector": "Aves|Insecta",
    "wktString": "POLYGON ((-72.147216796875 41.492120839687786, -72.147216796875 43.11702412135048, -69.949951171875 43.11702412135048, -69.949951171875 41.492120839687786, -72.147216796875 41.492120839687786))",
    "traitSelector": ""
  }
}
```

Example request:

```sh
curl -H "Content-Type: application/json" -X POST -d '{"selector":{"uuid":"fde214ae-b44c-53df-8838-14d55bba8d4a","taxonSelector":"Aves|Insecta","wktString":"POLYGON ((-72.147216796875 41.492120839687786, -72.147216796875 43.11702412135048, -69.949951171875 43.11702412135048, -69.949951171875 41.492120839687786, -72.147216796875 41.492120839687786))","traitSelector":""}}' http://api.effechecka.org/checklist 
```

Example response:

```json
{
  "selector": {
    "uuid": "fde214ae-b44c-53df-8838-14d55bba8d4a",
    "taxonSelector": "Aves|Insecta",
    "wktString": "POLYGON ((-72.147216796875 41.492120839687786, -72.147216796875 43.11702412135048, -69.949951171875 43.11702412135048, -69.949951171875 41.492120839687786, -72.147216796875 41.492120839687786))",
    "traitSelector": ""
  },
  "status": "ready",
  "items": [
    {
      "taxon": "Animalia|Chordata|Aves|Passeriformes|Paridae|Poecile|atricapillus|Poecile atricapillus (Linnaeus, 1766)",
      "recordcount": 285403
    },
    {
      "taxon": "Animalia|Chordata|Aves|Passeriformes|Turdidae|Turdus|migratorius|Turdus migratorius Linnaeus, 1766",
      "recordcount": 257860
    }
  ]
}

```

# /checklist.tsv
## GET /checklist.tsv

Retrieves all checklist items, in order of decreasing frequency of occurrence, that match specified criteria. If no results are available, a checklist can be requested by make a call to /checklist .

Supported parameters are those of /checklist and :

 query param name | required | example | description
--- | --- | --- | ---
limit | no | 2 | limits the number of returned checklist items. If no limit is provided all checklist items are returned.


Example of first 5 most occurring big sharks in the Gulf of Mexico would be something like [/checklist.tsv?limit=5&taxonSelector=Elasmobranchii&traitSelector=bodyMass%20>%2010%20kg&wktString=POLYGON%20%28%28-97.822265625%2018.312810846425442%2C%20-97.822265625%2031.05293398570514%2C%20-80.595703125%2031.05293398570514%2C%20-80.595703125%2018.312810846425442%2C%20-97.822265625%2018.312810846425442%29%29](http://api.effechecka.org/checklist.tsv?limit=5&taxonSelector=Elasmobranchii&traitSelector=bodyMass%20>%2010%20kg&wktString=POLYGON%20%28%28-97.822265625%2018.312810846425442%2C%20-97.822265625%2031.05293398570514%2C%20-80.595703125%2031.05293398570514%2C%20-80.595703125%2018.312810846425442%2C%20-97.822265625%2018.312810846425442%29%29), or [/checklist.tsv?limit=5&uuid=f4187ef2-ffee-5a96-a7cb-3b9544443cca](http://api.effechecka.org/checklist.tsv?uuid=f4187ef2-ffee-5a96-a7cb-3b9544443cca).

Example response

```tsv
taxonName	taxonPath	recordCount
Carcharhinus leucas (Müller & Henle, 1839)	Animalia|Chordata|Elasmobranchii|Carcharhiniformes|Carcharhinidae|Carcharhinus|leucas|Carcharhinus leucas (Müller & Henle, 1839)	10422
Rhincodon typus Smith, 1828	Animalia|Chordata|Elasmobranchii|Orectolobiformes|Rhincodontidae|Rhincodon|typus|Rhincodon typus Smith, 1828	524
Sphyrna tiburo (Linnaeus, 1758)	Animalia|Chordata|Elasmobranchii|Carcharhiniformes|Sphyrnidae|Sphyrna|tiburo|Sphyrna tiburo (Linnaeus, 1758)	367
Carcharhinus falciformis (Müller & Henle, 1839)	Animalia|Chordata|Elasmobranchii|Carcharhiniformes|Carcharhinidae|Carcharhinus|falciformis|Carcharhinus falciformis (Müller & Henle, 1839)	277
Carcharhinus longimanus (Poey, 1861)	Animalia|Chordata|Elasmobranchii|Carcharhiniformes|Carcharhinidae|Carcharhinus|longimanus|Carcharhinus longimanus (Poey, 1861)	257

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

]

```

# selector uuid

Selector uuids are algorithmically derived from selectors (e.g. taxonSelector, wktString, traitSelector) using uuidv5 (see https://github.com/effechecka/effechecka-selector for more information). 

After initially requesting and processing a checklist or occurrences using explicit selectors, a selector uuid may be used to fetch associated checklist or occurrences. On requesting a checklist or occurrences with a uuid that has no associated lists, an error code 400 ("Bad Request") will be provided. 

Selector uuids are used because they provide a fixed length, unique identifier for a specific query (or selectors). Also, the uuids can be re-calculated as long as you know the associated selectors (see https://github.com/effechecka/effechecka-selector). This means that you have a decentralized mechanism to issue an unique identifier for selectors. 

Internally, the uuids are used to efficiently store and lookup data associated with checklists and occurrences.  
