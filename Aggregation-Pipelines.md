# Aggregation Pipelines
If you want to query data from the system, but need aggregated data, e.g. the mean value of an hour for a given sensor, you can make use of the aggregation pipeline inside of open.WARE.

That aggregation service handling pipeline is available via API. In order to access it, you need to be authenticated and either provide a valid JWT via Bearer Token or an OD-SESSION Header with an valid session token in the request header.

## Enpoint
The Endpoint is available at
`{{BASE_URL_OF_OPENWARE}}/api/transform/pipe`

## Payload
You need to provide a payload in the following form
```json
{stages:[
		{action:"name_of_action", params:{}//Params are specific to action},...
		{action:"last_action_of_Pipeline", params:{foo:"bar"}
		]
}
```
The above example shows an exemplary payload. When the service receives a pipeline it will try to process each step sequentially and pass the resulting data of each action to its successor. Thereby it is possible to multiple transformation steps in sequence.

It is important to note, that after each stage, the system will check if the provided user (JWT or Session) has access to the result of the stage. If not, the pipeline processing will be canceled and an error will be thrown.
