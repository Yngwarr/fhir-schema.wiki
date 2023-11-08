When you want to define object with specific fields, you can use `elements` key


### Example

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