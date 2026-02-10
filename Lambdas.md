All lambda expressions in the standard library that's provided with Jolt require a JSON-defined lambda to operate on, which will take a single parameter and return a value. In the first step towards making that behavior a bit more customizable, you're now allowed to use JSON lambdas in your custom external methods as well.

## How does this work?

Your external method only knows about .Net types, not JSON, and you really shouldn't have to deal with JSON in there anyway. That's why you're able to define a method, registered with Jolt as normal, that takes an `IEnumerable<T>` sequence as a parameter along with a second parameter of type `Func<T, TResult>`. When your method is invoked, the sequence will be passed to your method and the JSON lambda you specify is wrapped and handed to you as the delegate so you can invoke it like you normally would. You are also welcome to pass back an `IEnumerable<>` from your method invocation, allowing easier use of the C# `yield` syntax.

The caveat here is that you need to use a type of `T` and type of `TResult` that Jolt can handle effectively as JSON, which means that it can be a `string`, `long`, `double`, `bool`, `IJsonToken`, `IJsonObject`, or `IJsonArray`. Any complex objects you need will have to be used as one of the JSON abstractions.

Let's take a look at some examples. Say we have a custom method like this:
```csharp
[JoltExternalMethod("customFilter")]
public static IEnumerable<long> CustomFilter(IEnumerable<string> sequence, Func<string, long> convertStringToLong)
{
    foreach(var value in sequence)
    {
        var result = convertStringToLong(value);
        
        if (result <= 5)
        {
            continue;
        }

        yield return result;
    }
}
```
Prior to version `1.4.7` of Jolt, this would be an uncallable external method. However, now we can create a transformer like this:
```json
{
    "result": "#valueOf($.someStringArray)->#customFilter(@x: #toInteger(@x))"
}
```
And with a source document containing this:
```json
{
    "someStringArray": ["5", "10", "2", "15"]
}
```
You'll get the following output (assuming that your own method implementation doesn't alter the result):
```json
{
    "result": [10, 15]
}
```