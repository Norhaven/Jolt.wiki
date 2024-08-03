This is your introduction to querying and evaluating JSON! Let's get started.

```json
{
    "text": "This is some text",
    "smallText": "small",
    "noText": null
}
```

All examples will use this same source JSON and you can see some different options for how you might go about transforming it.

## General Methods

The methods in this section will cover a few general ways of interacting with your data.

### valueOf

Retrieving a value from a JSON query is the first step, which is what this method does. Let's make a transformer to read the property values above and set some new properties in your output.

```json
{
    "renamedText": "#valueOf($.text)",
    "renamedSmallText": "#valueOf($.smallText)"
}
```
The resulting transformed JSON will look like this:
```json
{
    "renamedText": "This is some text",
    "renamedSmallText": "small"
}
```

### exists

Sometimes it's useful to check and see if a value even exists in a source property.
```json
{
    "textExists": "#exists($.text)",
    "noTextExists": "#exists($.noText)"
}
```
The result will be a boolean value and reflect the null status appropriately.
```json
{
    "textExists": true,
    "noTextExists": false
}
```

## String Methods

### indexOf
### length
### substring
### contains
### joinWith
### splitOn
### append
### any