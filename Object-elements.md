When you define `elements`, you describe an object where each element represents a key in the data that’s being validated.


### Example:

``` yaml
elements:
  family: {type: string}
  given:  {type: string, array: true}
```
> The object defines two string fields: `family` and `given` as an array

#### Valid values
``` yaml 
family: text
```
``` yaml 
family: text
given: [text, text]

```
#### Invalid values

``` yaml
myfield: text

# The `myfield` entry is  invalid because it is not an allowed field within the schema
```

``` yaml
unknown: text
given: [text, text]

# The `myfield` entry is  invalid because it is not an allowed field within the schema
```