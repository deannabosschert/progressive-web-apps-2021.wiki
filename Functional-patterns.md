## Modules
Ik heb alles opgesplitst in modules om onderstaande regel te kunnen handhaven. Werkt ook fijner en maakt alles re-usable.

## Functions return one thing
Ik heb vanaf het moment dat ik ben gaan werken met modules, ernaar gestreefd om elke functie zo kort en beknopt mogelijk te maken. 

```js
require('dotenv').config()
const fetch = require("node-fetch") // i've placed those here because of readability
const endpoint = "https://www.flickr.com/services/rest/"
const method = "flickr.photosets.getPhotos"
const api_key = "daae0f655b02ece802021848177b2903"
const user_id = "169241155%40N05"
const format = "format=json&nojsoncallback=1"
const photoset_id = "72157718035090188"
const extras = "extras=license%2C+date_upload%2C+date_taken%2C+owner_name%2C+icon_server%2C+original_format%2C+last_update%2C+geo%2C+tags%2C+machine_tags%2C+o_dims%2C+views%2C+media%2C+path_alias%2C+url_sq%2C+url_l%2C+url_s%2C+url_m%2C+url_t%2C+o_dims"
const apiLink = `${endpoint}?method=${method}&api_key=${api_key}&photoset_id=${photoset_id}&user_id=${user_id}&extras=${extras}&${format}`
console.log(apiLink)

module.exports = function getData() { // get data from flickr endpoint, queries included in .env already
  return fetch(apiLink)
  // return fetch(process.env.API_LINK)
  .then(res => res.json())
}
```

ik heb hier gekozen voor het gebruiken van de assembled ApiLink ipv die uit de .env-file; die doet het ook, maar voor de uitleg mbt het vak zelf ('hoe is ie samengesteld?') leek mij dit wat duidelijker.


```js
module.exports = function filterData(data) {
return photoset = {
    owner: data.photoset.ownername,
    ownerID: data.photoset.owner,
    albumname: data.photoset.title,
    amount: data.photoset.total,
    photos: data.photoset.photo.map(data => {
      const tags = data.tags.split(' ')
      const mapTags = tags.map(tag => {
        return {
          tag: tag
        }
      })
      return {
        id: data.id,
        title: data.title,
        tags: mapTags,
        date: data.datetaken,
        views: data.views,
        o_dims: data.o_dims,
        url_thumbnail: data.url_t,
        url_small: data.url_s,
        url_medium: data.url_m,
        url_large: data.url_l,
        height_t: data.height_t,
        width_t: data.width_t,
        height_s: data.height_s,
        width_s: data.width_s,
        height_m: data.height_m,
        width_m: data.width_m,
        height_l: data.height_l,
        width_l: data.width_l,
      }
    })
  }
  return photoset
}

```

En ja, ik weet dat dat in principe ook prima direct gereturnde waarden konden zijn maar ik vond het fijner lezen/werken als ik sneller kan zien over wat het gaat en wat het doet.


## Arrow functions
Ik gebruik veelal arrow functions, dit houdt in dat ik bijv m'n code gerefactored heb van basically:

```js
module.exports = async function () {
  try {
    return cleanPhotographs = await getData() // wait for data
      .then(function(data) {
        return filterData(data) // filter usable data
      })
  } catch (err) {
    console.error(err)
  }
}
```

naar:

```js
module.exports = async (variable) => {
  try {
    return cleanPhotographs = await getData() // wait for data
      .then(data => filterData(data)) // filter usable data   
  } catch (err) {
    console.error(err)
  }
}
```

## Procedural programming
Ik had volgens de regels van procedural programming, graag '1 input 1 output' willen gebruiken, maar ik gebruik te weinig data om hier iets complex van te maken.

# Higher Order Functions
Ik maak hier ook veelvuldig gebruik van; het is een functional pattern waarbij je een een functie als variabele gebruikt (en ook direct kan returnen). Als je bijv over een array heen mapt en daar een transformatie op loslaat, hoef je niet eerst iets te doen als

```js
function removeWhitespace(data, variable) {
  const getrimdeVariabele = data.map((item) => {
    const trimmed = item[variabele].trim()
    return {[variable]: trimmed}
  })
  return getrimdeVariabele
}
```

maar kun je dat gewoon als volgt doen:

```js
function removeWhitespace(data, variable) {
  return data.map((item) => {
    return {[variable]: item[variable].trim()}
  })
}
```
s