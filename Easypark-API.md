So easypark is a bit different... They require an area given as two latitute / longitude positions and appears to have a max area size meaning we will probably have to make several requests to cover the entire Gothenburg area, the max area seems to be around ~0.05 lat * ~0.05 lon

**Request**: Post request sent to [https://easypark.se/api/b2c/parking/parkingareas](https://easypark.se/api/b2c/parking/parkingareas) with the following json:
```Json
{
    "areas": [],
    "pos": {
        "lat1": "double",
        "lat2": "double",
        "lon1": "double",
        "lon2": "double",
    }
}
```

Please note that the lat/lon 1 coordinate needs to be top right relative to lat/lon 2 on a northfacing map. This could also be described as (in sweden) lat1 > lat2, lon1 > lon2.

**Response**:

```Json
[  
    {  
        "id":"int",
        "countryCode":"string",
        "city":"string",
        "address":{  
            "countryCode":"string",
            "city":"string",
            "postalCode":"string",
            "street":"string",
            "street2":"string",
            "street3":"string"
        },
        "parkingOperatorId":"int",
        "parkingOperatorName":"string",
        "parkingOperatorStickerType":"string",
        "areaNo":"int",
        "areaName":"string",
        "status":"string",
        "areaType":"string",
        "accessType":"string",
        "ownerType":"string",
        "penaltyType":"string",
        "stickerInWindowType":"string",
        "priceInfo":"string",
        "preBookingArea":"string",
        "availablityOnly":"boolean",
        "multipleChoiceArea":"boolean",
        "multipleChoiceAreaHeader":"string",
        "gatedAnprAccess":"bool",
        "logoUrl":"string",
        "hasParkingStopNumbers":"bool",
        "images":[  

        ],
        "geoData":{  
            "geoJson":[  

            ],
            "centroids":[  
                {  
                    "lat":"double",
                    "lon":"double"
                }
            ],
            "geomHashes":[  

            ]
        },
        "allowLicensePlateChange":"bool",
        "areaInSquareMeters":"int"
    }
]
```

**Please note that the geoData object can differ in it's content as it can either just describe a point on the parkingarea or describe the entire parking area.**