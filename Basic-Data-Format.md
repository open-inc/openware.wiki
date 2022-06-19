# Basic Data Format

The data retrieved from an open.WARE instance is formatted as JSON. The structure looks as follows:

```json
{
  "id": "UNIQUE_ID_IN_SOURCE",
  "name": "HUMAN READABLE NAME",
  "meta": {},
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
| ID  | Unique Identifier within source   |
|   |   |
|   |   |