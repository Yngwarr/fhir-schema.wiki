### boolean

[FHIR boolean](https://build.fhir.org/datatypes.html#boolean).

Example:

```json
{ "type": "boolean" }
```

Valid values:

```json
true

false
```

Invalid values:

```json
"true"
```

***

### integer

[FHIR integer](https://build.fhir.org/datatypes.html#integer).

Example:

```json
{ "type": "integer" }
```

Valid values:

```json
12

-300
```

Invalid values:

```json
1.0

2.71828

"42"
```

***

### unsignedInt

Same as [integer](#integer), but doesn't allow negative numbers.

Example:

```json
{ "type": "unsignedInt" }
```

Valid values:

```json
0

1

96
```

Invalid values:

```json
-1

9.2
```

***

### positiveInt

Same as [unsignedInt](#unsignedInt), but doesn't allow 0.

Example:

```json
{ "type": "signedInt" }
```

Valid values:

```json
1

96
```

Invalid values:

```json
0

-1

9.2
```

***

### decimal

[FHIR decimal](https://build.fhir.org/datatypes.html#decimal).

Example:

```json
{ "type": "decimal" }
```

Valid values:

```json
12

3.14

-62e+3
```

Invalid values:

```json
"9.2"
```

***

### dateTime

[FHIR dateTime](https://build.fhir.org/datatypes.html#dateTime).

Example:

```json
{ "type": "dateTime" }
```

Valid values:

```json
"2018"

"1973-06"

"1905-08-23"

"2015-02-07T13:28:17-05:00"

"2017-01-01T00:00:00.000Z"
```

Invalid values:

```json
"2015-02-07T13:28:17"

"12:00"
```

***

### time

[FHIR time](https://build.fhir.org/datatypes.html#time).

Example:

```json
{ "type": "time" }
```

Valid values:

```json
"12:03:00"

"13:37:12.132"
```

Invalid values:

```json
"23:02"

"26:83"

"2015-02-07T13:28:17"
```

***

### date

[FHIR date](https://build.fhir.org/datatypes.html#date).

Example:

```json
{ "type": "date" }
```

Valid values:

```json
"2018"

"1973-06"

"1905-08-23"
```

Invalid values:

```json
"2012-13-42"
```

***

### instant

[FHIR instant](https://build.fhir.org/datatypes.html#instant).

Example:

```json
{ "type": "instant" }
```

Valid values:

```json
"2015-02-07T13:28:17.239+02:00"

"2017-01-01T00:00:00Z"
```

Invalid values:

```json
"2015-02-07T13:28:17.239"

"2015-02-07T13:28+02:00"
```

***

### url

[FHIR url](https://build.fhir.org/datatypes.html#url).

Example:

```json
{ "type": "url" }
```

Valid values:

```json

"mailto:a@example.com"

"http://example.com"

"http://example.com:1337/hello?name=joe"

```

Invalid values:

```json
"http://example .com"
```

***

### xhtml

[FHIR xhtml](https://build.fhir.org/narrative.html#xhtml).

Example:

```json
{ "type": "xhtml" }
```

Valid values:

```json

"<narrative>
    <status value="additional"/>
    <div xmlns="http://www.w3.org/1999/xhtml">This is a simple example with only plain text</div>
</narrative>"

```

Invalid values:

```json
"http://example .com"
```

***

### uri
***

### id
***

### oid
***

### uuid
***

### canonical
***

### markdown
***

### base64binary
***

### base64Binary
***

### code
***

### string
