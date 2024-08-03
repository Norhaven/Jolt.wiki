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

The methods in this section will specifically cover operations on strings. Some of these will also apply to arrays but that usage will be discussed over [here](Arrays).

### indexOf

This will return the 0-based index of the first occurrence of the specified string.
```json
{
    "indexOfText": "#indexOf($.text, 'text')"
}
```
Which will create the following JSON:
```json
{
    "indexOfText": 13
}
```

### length

This will return the total number of characters in a string.
```json
{
    "lengthOfSmallText": "#length($.smallText)"
}
```
And that will create this JSON:
```json
{
   "lengthOfSmallText": 5
}
```

### any

This method checks to see if a string has at least one character in it. This is similar to the `exists` method but does not just check for null.
```json
{
    "hasText": "#any($.text)",
    "hasNoText": "#any($.noText)"
}
```
And the result is:
```json
{
    "hasText": true,
    "hasNoText": false
}
```

### contains

This method checks if a string contains a particular string.
```json
{
    "containsText": "#contains($.text, 'text')",
    "doesNotContain": "#contains($.text, 'invalid')"
}
```
And that will create:
```json
{
    "containsText": true,
    "doesNotContain": false
}
```

### append

This method will append at least one other string onto the specified string value. You may pass as many parameters as you want, all of which will be appended.
```json
{
    "appendedText": "#append($.text, 'first', 'second')"
}
```
Which creates this:
```json
{
    "appendedText": "This is some textfirstsecond"
}
```

### splitOn

This method will split a string into an array based on a delimiter string.
```json
{
    "pieces": "#splitOn($.text, ' ')"
}
```
That will create this:
```json
{
    "pieces": ["this", "is", "some", "text" ]
}
```

### substring

This method will take a part of a string as specified by an index range. The range syntax requires two periods with a number representing the start and end index on at least one side. Index values are offset from the beginning of the string, whereas prefixing a number with the `^` character will indicate that it is offset from the end.
```json
{
    "allCharsAfter": "#substring($.text, 2..)",
    "allCharsBetween": "#substring($.text, 2..5)",
    "allCharsBeforeEnd": "#substring($.text, ..^3)",
    "allCharsBetweenEnd": "#substring($.text, 2..^3)"
}
```
This will produce the JSON below.
```json
{
    "allCharsAfter": "is is some text",
    "allCharsBetween": "is ",
    "allCharsBeforeEnd": "This is some t",
    "allCharsBetweenEnd": "is some t"
}
```