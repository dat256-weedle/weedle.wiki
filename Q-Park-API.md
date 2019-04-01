[Q-Park](https://www.q-park.se/):

Endpoint: [https://www.q-park.se/api/websitesearch/GetParkingFacilities](https://www.q-park.se/api/websitesearch/GetParkingFacilities)

**Post**: 
```json
{
    "IsOnlineSales": "bool",
    "Latitude": "double",
    "Longitude": "double"
}
```

**Response**: 
```json
{
    "ParkingFacilities": [
         {
          "Latitude": "double",
          "Longitude": "double",
          "Distance": "double",
          "Title": "string",
          "Description": "string",
          "DetailsUrl": "string",
          "PrebookingUrl": "string",
          "IsPrebookingEnabled": "bool",
          "ImageUrl": "string",
          "SeasonTicketUrl": "string",
          "IsSeasonTicketEnabled": "bool",
          "IsValueCardEnabled": "bool",
          "ValueCardUrl": "string",
          "city": "string",
          "FormattedDistance": "string",
          "ID": "UUID?/string",
          "GtmEComPrebookingAddToCardJson": "UUID?/string"
          }
    ]

}
```
The response also contains several other (for us) irrelevant ECOM BS.