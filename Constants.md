There are 2 ways to declare data invariants.

## Fixed

If you want a value to have the exact predefined value, you can use `"fixed"`
option, like so:

```yaml
system:
  type: "hl7.fhir.r4.core#4.0.1/uri"
  fixed: "http://terminology.hl7.org/CodeSystem/observation-category"
code:
  type: "hl7.fhir.r4.core#4.0.1/code"
```

In this case, the following data is compliant to schema:

```yaml
system: "http://terminology.hl7.org/CodeSystem/observation-category"
code: "vital-signs"
```

But the this is isn't:

```yaml
system: "http://expample.org/category"
code: "vital-signs"
```

## Pattern


