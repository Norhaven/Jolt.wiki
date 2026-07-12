This is all about arrays! Let's dive in and take a look at the source JSON we'll be using.
```json
{
    "arrayOfNumbers": [ 1, 5.5, 2 ],
    "arrayOfStrings": [ "one", "two", "three" ],
    "arrayOfObjects": [
        {
            "name": "Bob",
            "value": 1
        },
        {
            "name": "Joe",
            "value": 2
        },
        {
            "name": "Joe",
            "value": 1
        }
    ]
}
```

Some of these methods will optionally take a lambda expression to allow further refining your results. When optional, both ways will be demonstrated.

## length

This returns the number of elements in the array.
```json
{
    "count": "#length($.arrayOfNumbers)"
}
```
And the output will be:
```json
{
    "count": 3
}
```

## joinWith

This will join all of the array elements in sequential order, separated by the specified delimiter.
```json
{
    "combined": "#joinWith($.arrayOfNumbers, ',')"
}
```
And the output will be:
```json
{
    "combined": "1,5.5,2"
}
```

## any

This will be true if at least one array element exists that matches the predicate (if present).
```json
{
    "atLeastOne": "#any($.arrayOfNumbers)",
    "atLeastOneThree": "#any($.arrayOfObjects, @x: @x.value == 3)"
}
```
And the output will be:
```json
{
    "atLeastOne": true,
    "atLeastOneThree": true
}
```

## contains

This will be true if any element of the array matches the provided value.
```json
{
   "isContained": "#contains($.arrayOfStrings, 'one')"
}
```
And the output will be:
```json
{
    "isContained": true
}
```

## max

This will return the maximum value present in an array of numbers.
```json
{
    "maxValue": "#max($.arrayOfNumbers)",
    "maxValueOfProperty": "#max($.arrayOfObjects, @x: @x.value)"
}
```
And the output will be:
```json
{
    "maxValue": 5.5,
    "maxValueOfProperty": 2
}
```

## min

This will return the minimum value present in an array of numbers.
```json
{
    "minValue": "#min($.arrayOfNumbers)",
    "minValueOfProperty": "#min($.arrayOfObjects, @x: @x.value)"
}
```
And the output will be:
```json
{
    "minValue": 1,
    "minValueOfProperty": 1
}
```

## sum

This will return the sum of all elements in an array of numbers.
```json
{
    "total": "#sum($.arrayOfNumbers)",
    "totalOfProperty": "#sum($.arrayOfObjects, @x: @x.value)"
}
```
And the output will be:
```json
{
    "total": 8.5,
    "totalOfProperty": 4
}
```

## average

This will return the average value present in an array of numbers.
```json
{
    "averageValue": "#average($.arrayOfNumbers)",
    "averageValueOfProperty": "#average($.arrayOfObjects, @x: @x.value)"
}
```
And the output will be:
```json
{
    "averageValue": 2.833333,
    "averageValueOfProperty": 1.33333
}
```

## orderBy

This will return the numeric array with its elements ordered in ascending order.
```json
{
    "ordered": "#orderBy($.arrayOfNumbers)",
    "orderedObjects": "#orderBy($.arrayOfObjects, @x: @x.value)"
}
```
And the output will be:
```json
{
    "ordered": [ 1, 2, 5.5 ],
    "orderedObjects": [
        {
            "name": "Bob",
            "value": 1
        },        
        {
            "name": "Joe",
            "value": 1
        },
        {
            "name": "Joe",
            "value": 2
        }
    ]
}
```

## orderByDesc

This will return the numeric array with its elements ordered in descending order.
```json
{
    "ordered": "#orderByDesc($.arrayOfNumbers)",
    "orderedObjects": "#orderByDesc($.arrayOfObjects, @x: @x.value)"    
}
```
And the output will be:
```json
{
    "ordered": [ 5.5, 2, 1 ],
    "orderedObjects": [
        {
            "name": "Joe",
            "value": 2
        },
        {
            "name": "Bob",
            "value": 1
        },        
        {
            "name": "Joe",
            "value": 1
        }        
    ]
}
```

## groupBy

This method will group an array of objects by the provided property name into an array of a grouped structure.
```json
{
    "groupedObjects": "#groupBy($.arrayOfObjects, @x: @x.value)"
}
```
And the output will be:
```json
{
    "groupedObjects": [
        {
            "key": 2,
            "results": [
                {
                    "name": "Joe",
                    "value": 2
                }
            ]
        },
        {
            "key": 1,
            "results": [
                {
                    "name": "Bob",
                    "value": 1
                },
                {
                    "name": "Joe",
                    "value": 1
                }
            ]
        }     
    ]
}
```

## summarizeWith

This method will summarize a grouped array using a property within each group results. For example, the following snippet will group the object array by its `name` property, then for each grouped set of results it will find the maximum value in that result set's `value` property. 
```json
{
    "summary": "#groupBy($.arrayOfObjects, @x: @x.name)->#summarizeWith(@group: #max(@group.results, @x: @x.value))"
}
```
And the output will be:
```json
{
    "summary": [
        {
            "key": "Bob",
            "value": 1
        },
        {
            "key": "Joe",
            "value": 2
        } 
    ]
}
```