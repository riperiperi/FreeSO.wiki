# Public API

**TODO - ToC**
```
##### Table of Contents  
[Headers](#headers)  
[Emphasis](#emphasis)  
...snip...    
<a name="headers"/>
## Headers
```

## Overview
This document describes the resources that make up FreeSO's public API. It is currently in beta and subject to change at any time.

The live server API, `api.freeso.org` can be accessed via HTTP or HTTPS. You should use HTTPS to access the live server API unless absolutely necessary. This documentation will include examples using the live server, but if you are building and testing new API features in a dev build, just replace `api.freeso.org` with whatever your API URL is (ex. `localhost:9000/userapi/city/001/city.json`).

***

## Lot Thumbnails
```
/userapi/city/{shardId}/{lotLocation}.png
```
Returns a lot's thumbnail image.

### Parameters
| Name | Type | Description |
| ---- | ---- | ----------- |
| `shardId` | `integer` | The value of `shard_id` in `fso_shards` for a city. This will likely always be `1`. |
| `lotLocation` | `integer` | The location of a reserved lot. |

### Response
![Sunrise Crater Town Hall thumbnail](https://api.freeso.org/userapi/city/1/13828397.png)

### Live Response
<https://api.freeso.org/userapi/city/1/13828397.png>

## city.json
```
/userapi/city/{shardId}/city.json
```
Returns every reserved lot, its name, online lots, and all online lot's populations.

> **Warning:** This endpoint may be deprecated in favor of recent API additions. You should only use this endpoint if you need every reserved lot.

### Parameters
| Name | Type | Description |
| ---- | ---- | ----------- |
| `shardId` | `integer` | The value of `shard_id` in `fso_shards` for a city. This will likely always be `1`. |

### Response Description
| Name | Type | Description |
| -- | -- | --------- |
| `names` | `array[string]` | An array of every lot name in alphabetical order. |
| `reservedLots` | `array[integer]` | An array of every reserved lot's location (the index matches up with the names array). |
| `activeLots` | `array[integer]` | An array of lot locations for lots that are open. |
| `onlineCount` | `array[integer]` | An array of lot population for lots that are open (the index matches up with the activeLots array). |

### Response
```
{
  names: [
    "Sunrise Crater Town Hall",
    "M.O.M.I. Headquarters"
  ],
  reservedLots: [
    13828397,
    13828398
  ],
  activeLots: [
    13828397
  ],
  onlineCount: [
    10
  ]
}
```
### Live Response
<https://api.freeso.org/userapi/city/1/city.json>

***

## Extending The API
If the API is missing some data you think would be beneficial, you can open an [issue](https://github.com/riperiperi/FreeSO/issues) to discuss it, but the best solution would be to submit a [pull request](https://github.com/riperiperi/FreeSO/pulls) yourself. [This PR](https://github.com/riperiperi/FreeSO/pull/152) by [@Cowplant-Simmer-Collin](https://github.com/Cowplant-Simmer-Collin) is a great example of how to add new API features.

## Notable Projects Using The API
The following are popular projects known to consume the API. They should be notified of any breaking changes. Feel free to add your own to this list.
* [TSOMania](http://www.tsomania.net/)
* [FreeSO Dashboard](https://dashboard.thecode.house) [@dotequals](https://github.com/dotequals)