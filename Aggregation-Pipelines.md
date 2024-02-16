# Aggregation Pipelines
If you want to query data from the system, but need aggregated data, e.g. the mean value of an hour for a given sensor, you can make use of the aggregation pipeline inside of open.WARE.

That aggregation service handling pipeline is available via API. In order to access it, you need to be authenticated and either provide a valid JWT via Bearer Token or an OD-SESSION Header with an valid session token in the request header.

## Enpoint
The Endpoint is available at
`{{BASE_URL_OF_OPENWARE}}/api/transform/pipe`

## Payload
You need to provide a payload in the following form
`JSON {stages:[{action:"name_of_action", params:{}}]`