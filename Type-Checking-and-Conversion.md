This is where we talk about how you might determine what type a JSON value is or convert it to a different type.
```json
{
    "integer": 1,
    "decimal": 1.12,
    "string": "true",
    "boolean": true,
    "array": []
}
```
All examples will use this same source JSON and you can see some different options for how you might go about inspecting it. For convenience, we'll be using the piped method syntax to make things a little more clean and readable, but you can invoke them like regular methods as well (e.g. `#isInteger(#valueOf($.integer))`). 

Additionally, keep in mind that underlying numeric types in JSON are flexible and so the difference between an integer (i.e. a whole number) and a decimal (i.e. has a decimal point) can come down to whatever the current value happens to look like.

## isInteger / isDecimal / isString / isBoolean / isArray

A transformer testing for all of those types on these properties would look like this:
```json
{
    "integer": "#valueOf($.integer)->#isInteger()",
    "decimal": "#valueOf($.decimal)->#isDecimal()",
    "string": "#valueOf($.string)->#isString()",
    "boolean": "#valueOf($.boolean)->#isBoolean()",
    "array": "#valueOf($.array)->#isArray()"
}
```
And that will create the following output:
```json
{
    "integer": true,
    "decimal": true,
    "string": true,
    "boolean": true,
    "array": true
}
```

## toInteger / toString / toDecimal / toBoolean

A transformer for converting all of those to a different type would look something like this:
```json
{
    "integer": "#valueOf($.integer)->#toDecimal()",
    "decimal": "#valueOf($.decimal)->#toInteger()",
    "string": "#valueOf($.string)->#toBoolean()",
    "boolean": "#valueOf($.boolean)->#toString()",
    "array": "#valueOf($.array)->#isArray()"
}
```
And that will create this output:
```json
{
    "integer": 1,
    "decimal": 1,
    "string": true,
    "boolean": "true"
}
```
You'll notice a few things about the numeric values at this point. The initial value of `integer` was 1 and conversion to decimal didn't seem to modify the value at all, which is expected. There's no reason to make that visually represented as a `1.0` just due to conversion, but if you had tried to immediately use it in a situation requiring a decimal it would have worked just fine. For example, let's chain a type check after it just to be sure.
```json
{
    "isDecimal": "#valueOf($.integer)->#toDecimal()->#isDecimal()"
}
```
That would produce this output:
```json
{
    "isDecimal": true
}
```
Another thing that you may notice is that the `toInteger` conversion on the `decimal` property resulted in a value of `1`. This is due to truncating the values after the decimal point and not rounding (there is a library method called `roundTo` for that if you need it), so you will only get the whole number without the extra precision afterwards.