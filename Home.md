# ECCF Asset Mapping Documentation



## Initial Project Goal: 

Mapping the below datasets onto one map

* Who is the intended user? Creatives? Planners? Locals and visitors of the region looking for arts and culture?
* A platform to connect resources to users, as well as a dataset for running analyses 

### Dataset 1: [Creative Ground](https://www.creativeground.org/)
* A community-generated and managed platform for creatives and spaces to connect and share their work, built by our partners New England Foundation for the Arts (NEFA)
* A complementary resource to [NEFA's creative economy grants and programs](https://www.nefa.org/grants-programs/creative-economy)
* A regional creative economy research database/asset map, available via API 
* Access requested via [this survey](https://www.surveymonkey.com/r/CreativeGroundAPI) on 4/26/22 - KTN
* Access also requested via [this survey](https://www.surveymonkey.com/r/CreativeGroundAPI) on 5/4/22 - TAMC

### Dataset 2: [Creative County](https://www.creativecounty.org/)
* Essex's resource for arts and culture events, spaces, opportunities
* Made by our partners and potential future project funders Essex County Community Foundation (ECCF)
* Annis in A&C department has said they are willing to share access to their API

### Dataset 3: [Our Airtable Arts Facilities Database](https://airtable.com/appY1urvcJd9UmNyr/tbl4pVFGyLDgNJd3p/viwDxjGVEIjlK78WQ?blocks=bipt4s2w5g050duUt)
* More info in the #artsculturedata Slack room and [GH repo](https://github.com/MAPC/arts-and-culture-asset-list)
* This data was collected from 11 sources (notes in Airtable note pad app have descriptions)
* In terms of geo fields, data includes street addresses but do not yet include latlon or building id's for web mapping

### Dataset 4: [MACRIS](https://mhc-macris.net/#!/) (Non-essential) 
* State managed dataset
* It's not critical that we investigate this like the others. Mentioning it for context. This site got a recent overhaul and may now have an API. It does not have much overlap with the other datasets and it is not essential to include in a joined map.



## Initial Questions & Suggestions:

### Preparing the Data:

* Can/will it be worth it to have all of these be synced into one Airtable then synced to a map for easy management?
* Can we get access to make regular requests to these API/sources?
* On which fields are we joining these datasets to building-level spatial data?

### Mapping Technical Challenges:

* Can/will it be worth it to have these datasets be layered in one map?
* If yes, what tools would you recommend we use to accomplish this? 
* Mapbox tilesets vs. Esri feature services?
* If yes, how might we schedule these regular API requests? Cron/Zapier?
* How can we create a map that is similar to this [SF example](https://culturecompass.org/) (we had previously come close with Airtable data here, in this now [broken map](https://staging.art-spaces.mapc.org/) )?

* [Mapbox: Display Buildings in 3D](https://docs.mapbox.com/mapbox-gl-js/example/3d-buildings/)

### Tool for Analysis:

* How might we build a web map and dataset that can be leveraged for MAPC planning projects that measure artist displacement or arts policy impact?
* How might we track historical changes over time in these datasets? Versioning?
* What database structural changes need to happen to make versions of this web map work?