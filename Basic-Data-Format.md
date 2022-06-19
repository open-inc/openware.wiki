# Basic Data Format

The data retrieved from an open.WARE instance is formatted as JSON. The structure looks as follows:

```json
{
    "id": "UNIQUE_ID_IN_SOURCE",
    "name": "HUMAN READABLE NAME",
    "meta": {
        "note": "",
        "address": "trips",
        "onChange": true,
        "referenceChange": false,
        "DeviceID": {
            "__type": "Pointer",
            "className": "OWPlcDevice",
            "objectId": "abcymSJ7gw"
        },
    "user": "SAME_AS_SOURCE",
    "source": "UNIQUE_NAME_OF_SOURCE",
    "valueTypes": [
        {
            "name": "Number Example",
            "unit": "s",
            "type": "Number"
        },
        {
            "name": "String example",
            "unit": "",
            "type": "String"
        },
        {
            "name": "Geo example",
            "unit": "",
            "type": "Geo"
        },
        {
            "name": "Boolean Example",
            "unit": "",
            "type": "Boolean"
        },
        {
            "name": "Generic Example",
            "unit": "",
            "type": "Object"
        }
    ],
    "values": [
        {
            "date": 1655622190774,
            "value": []
        }
    ]
}
```