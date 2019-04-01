The API for [ParkingGothenburg](https://www.parkeringgoteborg.se):

**Request**: Get request at [https://www.parkeringgoteborg.se/api/parkings/besoksomraden?parkingtype=1&vehicletype=1](https://www.parkeringgoteborg.se/api/parkings/besoksomraden?parkingtype=1&vehicletype=1)

**Please note that the response is ilformatted (missing linebreaks)**

**Response (after custom formatting)**:
```Json
[
    {
        "id": "int",
        "title": "string",
        "lat": "double",
        "lng": "double",
        "type": "string",
        "parkingspots": "string",
        "amountOfSpots": "string",
        "availableSpots": "string",
        "regularPrice": "string",
        "otherPrice": "string",
        "openingHours": "string",
        "paymentMethods": "string",
        "placecode": "string",
        "url": "string",
    }
]
```