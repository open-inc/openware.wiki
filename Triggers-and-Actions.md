# Triggers
# Actions
# Templating for Actions
Within all parameters and data fields of Action you can make use of a templating context object to fill your action's settings and texts dynamically. Templating can be done either via JSON-Path (old version) or via Apache Velocity Templates.
## JSON-Path Templates
You can use JSON-Path to retrieve information from the template context object, by inserting `{{#JSONPATH_STRING_HERE#}}` inside any field of the action. It will get replaced by the value that the JSON-Path resolves to.
### Example
Action:
```JSON
{
  "_id" : "ID",
  "type" : "email",
  "target" : "{{#$.user.email#}}",
  "topic" : "Alarm {{#$.data.name#}} triggered",
  "payload" : "Der Wert lag bei: {{#$.data.values[0].value[{{#$.options.item.dimension#}}]#}}",
  "extra" : { },
  "label" : "Email Notification",
  "templateType" : "jp"
}
```