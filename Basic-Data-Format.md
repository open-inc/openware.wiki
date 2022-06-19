# Basic Data Format

The data retrieved from an open.WARE instance is formatted as JSON. The structure looks as follows:

## Data Structure
```json
{
  "id": "UNIQUE_ID_IN_SOURCE",
  "source": "UNIQUE_NAME_OF_SOURCE",
  "name": "HUMAN READABLE NAME",
  "meta": {},
  "user": "SAME_AS_SOURCE",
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
      "name": "Boolean Example",
      "unit": "",
      "type": "Boolean"
    },
    {
      "name": "Geo example",
      "unit": "",
      "type": "Geo"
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
      "value": [
        5,
        "Test",
        false,
        {
          "type": "Feature",
          "geometry": {
            "type": "Point",
            "coordinates": [125.6, 10.1]
          },
          "properties": {
            "name": "Dinagat Islands"
          }
        },
        { "foo": "bar" }
      ]
    }
  ]
}
```

| Fieldname  |Description   |
|---|---|
| id  | Unique Identifier within source; globally unique if combined with source |
| source | Unique Identifier for source; globally unique if combined with id  |
| name  | Human readable name of the data source/sensor, e.g. 'Server HQ'  |
| meta| Store meta information about the data source. Can be used to store data, that might be required by third party systems. In the default implemenation this information is not stored immidiately but only after certain periods. Can be any JSON-Structure   |
| valueTypes| Array describing the values that this data source contains. E.g. for multidimensional sensors such as environment it might contain three entries for temperature, humidity and heat index. Each entry must be an JSON object containing a name, a unit and an type property  |
| values| Array containing values (actual sensor data). Each entry must be an JSON object containing a date and a value property. The date field contains a unix timestamp in milliseconds. The value field is an array conaining values, as described in 'valueTypes'-field  |