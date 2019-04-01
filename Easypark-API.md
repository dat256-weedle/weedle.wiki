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