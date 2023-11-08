To exclude specific fields, use the `excluded` key to list the fields that should be omitted from the base.

### Example
We're customizing the Patient resource. The gender field is explicitly excluded.
``` yaml
base: Patient
fqn: user-ig#1.0.0/my-fqn
url: http://example.com/my-ig/StructureDefinition/patient
excluded: [gender]
```
#### Valid values

``` yaml
resourceType: Patient
meta:
  profile: ['http://example.com/my-ig/StructureDefinition/patient']
active: true
```

### Invalid values

``` yaml
resourceType: Patient
meta:
  profile: ['http://example.com/my-ig/StructureDefinition/patient']
gender: male
```