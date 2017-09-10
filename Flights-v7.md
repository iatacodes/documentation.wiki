# API Docs

### Flights v7

Flights method will return a list of flights in real-time with coordinates.

**Endpoint:**

[https://iatacodes.org/api/v7/flights](https://iatacodes.org/api/v7/flights?api_key=YOUR-API-KEY)

**Required Params:**

`api_key` - your own api_key received after registration on [https://iatacodes.org/](https://iatacodes.org/)

**Optional Params:**

`bounds` - area to show planes on map, in format `south-west-lat,south-west-lng,north-east-lat,north-east-lng`

Result also can be filtered by any other param - `flight[icao_number]`, `flight[iata_number]`, `flight[number]`, `aircraft[reg_number]`, `airline[iata_code]`, `airline[icao_code]`, `departure[iata_code]`, `departure[icao_code]`, `arrival[iata_code]`, `arrival[icao_code]`

**Example Response:**

```javascript
{
  "airline" : {
    "icao_code" : "ASA",     // airline ICAO code
    "iata_code" : "AS"       // airline IATA code
  },
  "speed" : {
    "horizontal" : 877.848,  // airplane horizontal speed in Km/h
    "vertical" : 6.82752     // airplane vertical speed in Km/h
  },
  "flight" : {
    "number" : "772",        // flight number
    "iata_number" : "AS772", // flight IATA number
    "icao_number" : "ASA772" // flight ICAO number
  },
  "system" : {
    "updated" : 1505052264,  // last updated timestamp
    "squawk" : "7321"        // aircraft Squawk code
  },
  "status" : "en-route",     // flight status, landed, started, en-route
  "arrival" : {
    "icao_code" : "KEWR",    // ICAO code of arrival airport
    "iata_code" : "EWR"      // IATA code of arrival airport
  },
  "aircraft" : {
    "reg_number" : "N253AK", // aircraft registration number
    "icao24" : "A262AD",     // aircraft HEX number
    "icao_code" : "B739"     // aircraft code
  },
  "departure" : {
    "icao_code" : "KSAN",    // ICAO code of departure airport
    "iata_code" : "SAN"      // IATA code of departure airport
  },
  "geography" : {
    "direction" : 67,        // current aircraft direction in degrees (0 - 360)
    "latitude" : 33.5997,    // current aircraft latitude
    "longitude" : -115.8762, // current aircraft longitude
    "altitude" : 9243.06     // current aircraft altitude in meeters
  }
}
```