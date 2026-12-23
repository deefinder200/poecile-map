[View the Map](https://deefinder200.github.io/poecile-map/map.html)

# Overview
* A simple visualization of the contact zone between Black-capped Chickadees and Carolina Chickadees. Designed to be just one html file, built with [Leaflet](https://leafletjs.com).
* Can plot locations of the latest iNaturalist observations of Poecile (Chickadees) in North America that Need ID that an account has not reviewed. Loads 30 at a time and can be limited to observations near the contact zone.
* Click an observation to see its pictures, play its audio, view it on iNaturalist, or hide it until the page is reloaded.
* Can add Observations to the map. This will update the URL which you could use to share with others. More details about the URL below.
* Includes a measurement tool to help in determining distance between observation and contact zone. Carolina Chickadees are moving north at a rate of 1km/year [1] and this contact zone is from 2020 [2].

[1] Found in McQuillan et al. 2015. "Second, the hybrid zone is moving rapidly northward at a rate of approximately 10 km/decade, with P. carolinensis moving into territory historically occupied by P. atricapillus and displacing them (Bronson et al. 2003a; Reudink et al. 2007; Taylor et al. 2014a)."

[2] https://www.sibleyguides.com/bird-info/black-capped-chickadee/black-capped-carolina-chickadee/

# Contact Zone Colors
* green: Original contact zone
* pink: Expansion of contact zone

# Observation Colors
* orange: Observation with picture
* blue: Observation with audio
* green: Observation with both picture and audio
* pink: Specific observation added to map

# URL
Uses URL to control initial load of map i.e. `map.html#loadcurrent=false&observationid=344329184`. Variables can be added together with a `&` between key-value pairs.

**Variables**
* **loadcurrent**: By default, the map will load the current observations that Need ID. If you pass `loadcurrent=false` then the map will not load the current observations (unless `viewerid` is used).
* **viewerid**: Load current observations that Need ID for iNaturalist username.
* **observationid**: A comma-separated string of observation IDs to add to the map. These will be shown in pink. For example, `observationid=344329184` or `observationid=344329184,344447956`
* **loadchickadeecontactzone**: By default, the map will load the contact zone between Black-Capped and Carolina chickadees. If you pass `loadchickadeecontactzone=false` then the zone will not be displayed.
* **nearcontactzone**: By default, the map will load observations from all of North America. If you pass `nearcontactzone=true` then it will only load observations near the contact zone.

# Imagery
* **Satellite**: [EOxCloudless](https://cloudless.eox.at) by EOX IT Services GmbH (Contains modified Copernicus Sentinel data 2025). Free for non-commercial use only.
* **Sharper aerial (US only)**: USDA, USGS The National Map: Orthoimagery
* **Labels**: Data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, rendering © [EOX](https://maps.eox.at)
