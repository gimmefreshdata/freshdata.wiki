This page describes the web api used to search for occurrences, subscribe to notifications and list all active searches.

# /occurrences

To search for occurrences

 query param name | required 
--- | --- 
taxonSelector | yes 
wktString | yes 
limit | no 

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

same as /occurrences , only returns streaming csv file instead of json.

Example:

Get 2 occurrences of birds (Aves) or insects (Insecta) in the Boston area: [/occurrences.csv?limit=2&taxonSelector=Aves%2CInsecta&wktString=POLYGON%20((-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786))](http://apihack-c18.idigbio.org/occurrences.csv?limit=2&taxonSelector=Aves%2CInsecta&wktString=POLYGON%20((-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786)))

sample response:

```csv 

```

# /monitors

Returns list of monitors (aka active searches) that have been made. 

| query param name | required 
--- | --- | ---
taxonSelector | no 
wktString | no
traitSelector | no 
limit | no 



