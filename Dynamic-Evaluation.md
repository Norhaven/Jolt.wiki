There are times when you may want to evaluate a string as an expression instead of just as a string value. This is also very unsafe if you are pulling input strings in that might have side effects or security implications, so you must opt-in to Unsafe usage up front in your transformer if you really do need this ability. Be cautious! 

Let's take a look at the source JSON that will be used here.
```json
{
    "value": "1 + 3 - 2"
}
```
If you just transform by pulling the value, like this:
```json
{
    "result": "#valueOf($.value)"
}
```
Then the result will be a direct copy.
```json
{
    "result": "1 + 3 - 2"
}
```
We want to actually treat this as a Jolt expression, however, so we need to use a method.

## eval

Replacing the `valueOf` call with a call to `eval` will fire up the expression interpreter using the source property value as input.
```json
{
    "result": "#eval($.value)"
}
```
Using that instead will become this:
```json
{
    "result": "2"
}
```
You can also use this on the property name side of things as well.
```json
{
    "#eval($.value)": "#valueOf($.value)"
}
```
Which will output this:
```json
{
    "2": "1 + 3 - 2"
}
```