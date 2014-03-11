The URIs for all entities will have a common prefix

```
collection.americanart.si.edu/id/
```

The rest of the URI for each type of data will be defined as below. We follow the same URI scheme as the British Museum and the Yale Center for British Art.

In general the name of the column containing the URI should be a column that ends with `_URI`, for example `Object_URI`. We should be as systematic as possible so for example for objects use `Object_URI` and for constituents use `Constituent_URI`.

### Objects `E22_Man-Made_Object`
```
object/{ObjectID}
```

### Constituents `E21_Person`, and orgs too.
```
constituent/{ConsituentID}
```
In previous discussions we considered the idea of defining the URIs for constituents as `person/{ConsituentID}`. This creates the problem of distinguishing people and organizations in all tables that have constituents; in some of these tables we don't have the data to know which is which and it makes the mapping much harder.

* When a table has an `ConsitutentID`, use column name `Constituent_URI` to represent the URI.

### Identifiers `E42_Identifier`
We use identifiers in several contexts:
* Objects: `object/{ObjectID}/identifier`
* Constituents: `constituent/{ConsituentID}/identifier`

### `E82_Actor_Appellation`
```
constituent/{ConsituentID}/appellation
```

### `E63_Beginning_of_Existence`, `E64_End_of_Existence`
When these apply to people:
* `constituent/{ConsituentID}/birth`
* `constituent/{ConsituentID}/death`

### `E52_Time-Span`
The time-span URI should be the URI of the parent object + date.
For example for `E63_Beginning_of_Existence` it would be `constituent/{ConsituentID}/birth/date`

### Gallery locations `E53_Place`
```
location/{CurLocationID}
```
