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

## loop (for JSON arrays)

The loop method call must be used as a part of the property name because the property value will be used as a template for what the evaluation of the source JSON properties or array elements should look like after transformation. Additionally, the name of the resulting property must be specified using a variation on the piped method syntax. For example, the transformer may look like this:
```json
{    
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
You'll notice that, instead of using `valueOf`, we're using a different method called `loopValueOf`. The `valueOf` method starts from the root of the JSON document and searches for a path from there, which doesn't help us much because we need the source value based on the current property or element we're iterating over at the time. Let's talk about a few additional methods that are related to loops.

## loopValue

The `loopValueOf` method searches for a path that starts from the current loop value, working its way back towards the root if the path is not found, but if you just want the entire value then that's what this method is for. For example, if you had a transformer that does this:
```json
{
    "#loop($.someArray)->'resultArray'": [
        {
            "innerObject": "#loopValue()"
        }
    ]
}
```
You will get the following output:
```json
{
    "resultArray": [
        {
            "innerObject": {
                "number": 1
            }
        },
        {
            "innerObject": {
                "number": 2
            }
        }
    ]
}
```
Getting the entire value tends to be most useful if you have your own external method that needs access to the whole object to do some custom processing, so if that's your goal then you'll want your method to take a parameter of type `IJsonToken` and pass this in, like this:
```json
{
    "#loop($.someArray)->'resultArray'": [
        {
            "customName": "#someExternalMethod(#loopValue())"
        }
    ]
}  
```

## loopIndex

The loop index is just what it sounds like. This is the 0-based index of the current element or property of the array or object being iterated over. For example, if your transformer looks like this:
```json
{
    "#loop($.someArray)->'arrayResult'": [
        {
            "index": "#loopIndex()"
        }
    ]
}
```
Your output would look like this:
```json
{
    "arrayResult": [
        {
            "index": 0
        },
        {
            "index": 1
        }
    ]
}
```

## loop (for JSON properties)

Let's back up a little bit and talk about loops within an object scenario. If the path that your `loop` method call targets is an object, it will iterate over individual properties instead of array elements. This changes things a little bit, because assigning explicit property names in the template contents will just result in overwriting that same property for every new property the loop encounters (unlike arrays, where each element is a separate object and can have the same property name in each without conflict).

This means that you will need to have a different approach here and the methods we covered above may behave a little bit differently. Let's take a look.
```json
{
    "#loop($.someObject)->'resultObject'": {
        "index": "#loopIndex()",
        "value": "#loopValue()"
    },
}
```
That will output this:
```json
{
    "resultObject": {
        "index": 1,
        "value": 10
    }
}
```
So, what happened? The first property that was iterated over in the source JSON was the `text` property, which set the `index` property to `0` and the `value` property to `"This is some text"`. The second property that was iterated over was the `number` property, so that set the `index` property to `1` and the `value` property to `10`. So what can we do about it? Let's take a look at the next method.

## loopProperty

Like the `loop` method, this method is only valid on the property name side of your JSON. This will take the name of the current source property and use that as the name of the new property. For example:
```json
{
    "#loop($.someObject)->'resultObject'": {
        "#propertyName()": "#loopValue()"
    }
}
```
Remember, you're setting up a template that each property will use. This will now output:
```json
{
    "resultObject": {
        "text": "This is some text",
        "number": 10
    }
}
```
Now you've created a copy of your initial object but just renamed the property. Granted, there are easier ways to do that than looping, but you can use that as a starting point for further transformations.