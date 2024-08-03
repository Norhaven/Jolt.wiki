There is one way to perform a loop but there's a lot to talk about. Let's take a look at the source document we'll be using.
```json
{
    "someObject": {
        "text": "This is some text"
    },
    "someArray": [
        {
            "number": 1
        }
    ]
}
```

## loop

The loop method call must be used as a part of the property name because the property value will be used as a template for what the evaluation of the source JSON properties or array elements should look like after transformation. Additionally, the name of the resulting property must be specified using a variation on the piped method syntax. For example, the transformer may look like this:
```json
{
    "#loop($.someObject)->'resultObject'": {
        "textResult": "#loopValueOf($.text)"
    },
    "#loop($.someArray)->'resultArray'": [
        {
            "numberResult": "#loopValueOf($.number)"
        }
    ]
}
```