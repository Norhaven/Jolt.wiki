There are two methods that handle all conditional decisioning that we'll talk about here. For reference, all transformers will use this source JSON.
```json
{
    "booleanTrue": true,
    "booleanFalse": false,
    "trueString": "This is true",
    "falseString": "This is false"
}
```

## if

This method is your basic conditional `if` statement. The first parameter is a boolean condition, the second parameter is the expression to evaluate when the condition is true, and the third parameter is the expression to evaluate when false. The true or false expressions will only be evaluated when the value is true or false, respectively. Here's an example transformer to evaluate the fields in the source JSON.
```json
{
    "isTrue": "#if($.booleanTrue, $.trueString, $.falseString)",
    "isFalse": "#if($.booleanFalse, $.trueString, $.falseString)"
}
```
This will produce the following output:
```json
{
    "isTrue": "This is true",
    "isFalse": "This is false"
}
```

## includeIf

This method is a little bit more involved than your standard `if` expression but not a whole lot. There are times when you may want to conditionally include a JSON object as a property's value, so that's what this one does. This method is only valid to be used in the property name because the value is already an object that may contain additional evaluations. Additionally, you need to also include a string literal that is the name of the final transformed property using a variation on the piped method syntax. Let's take a look!

```json
{
    "#includeIf($.booleanTrue) into 'isTrue'": {
        "result": "#valueOf($.trueString)"
    },
    "#includeIf($.booleanFalse) into 'isFalse'": {
        "result": "#valueOf($.falseString)"
    }
}
```
The output of that transformation will be this:
```json
{
    "isTrue": {
        "result": "This is true"
    },
    "isFalse": null
}
```