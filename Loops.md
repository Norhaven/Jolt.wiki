There is one way to perform a loop but there's a lot to talk about. Let's take a look at the source document we'll be using.
```json
{
    "someObject": {
        "text": "This is some text",
        "number": 10
    },
    "someArray": [
        {
            "number": 1
        },
        {
            "number": 2
        }
    ]
}
```

## loop

The loop method call must be used as a part of the property name because the property value will be used as a template for what the evaluation of the source JSON properties or array elements should look like after transformation. Additionally, the name of the resulting property must be specified using a variation on the piped method syntax. For example, the transformer may look like this:
```json
{
    "#loop($.someObject)->'resultObject'": {
        "textResult": "#loopValueOf($.text)",
        "numberResult": "#loopValueOf($.number)"
    },
    "#loop($.someArray)->'resultArray'": [
        {
            "numberResult": "#loopValueOf($.number)"
        }
    ]
}
```
And that means that the resulting transformation will be:
```json
{
    "resultObject": {
        "textResult": "This is some text",
        "numberResult": 10
    },
    "resultArray": [
        {
            "numberResult": 1
        },
        {
            "numberResult": 2
        }
    ]
}
```
You'll notice that, instead of using `valueOf`, we're using a different method called `loopValueOf`. The `valueOf` method starts from the JSON document root and searches for a path from there, which doesn't help us much because we need the source value from the current property or object we're iterating over.