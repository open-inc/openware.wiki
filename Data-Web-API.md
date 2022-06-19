The data web api can be used to retreive data from an running open.WARE instance. The answer will be in JSON Format as described in [Basic Data Format](https://github.com/open-inc/openware/wiki/Basic-Data-Format). All requests must contain a `Authorization `header with an JWT-Bearer-Token or `OD-SESSION` header which contains a valid session for the running instance.  

## Items
The items API can be used to retrieve all items / sensors / data sources an user has access to. The repsonse will be an JSON array containing entries as described in [Basic Data Format](https://github.com/open-inc/openware/wiki/Basic-Data-Format)

The API is available via:

`{{host}}/api/data/items/`

You will receive an complete list of all data items available to the user including their current value. To limit the results to a specific source, just add the respective source tag as a route parameter:

`{{host}}/api/data/items/source`

The result will be filtered list only containig data items that belong to the source


## Live
The live API can be used to retrieve live values of a given data item at a given time. The api is available via:

`{{host}}/api/data/live/:SOURCE/:ID`

| Parameter|Description|
|----|----|
|SOURCE| The `source` tag of the data source the data item belongs to|
|ID| The data item's `id` within the source|

Sometimes it is desireable to access live data of certain point in time in the past. For this use case the API provides options to define the point in time and the amount of values to retrieve via query parameters 

`{{host}}/api/data/live/:SOURCE/:ID?at=TIMESTAMP&values=AMOUNT`

| Parameter|Description|
|----|----|
|TIMESTAMP| The timestamp in milliseconds for which lives values will be retrieved. Meaning that the system will return one or more values that were collected before or at the desired time(timestamp of value `<=` TIMESTAMP)|
|AMOUNT| Number of values to retreive, e.g. a value of 3 would return the last three value before TIMESTAMP|
## Historical
