### Sample Data

```
ConstituentID,City,County,State,Country,ConGeoCode
2,"Gloucester","","Massachusetts","United States","Place of Death"
2,"St. Petersburg","","","Russia","Place of Birth"
```
ConstituentID | City | County | State | Country | ConGeoCode |
--- | --- | --- | --- | --- | --- |
2 | Gloucester" |  | Massachusetts | United States | Place of Death
2 | St. Petersburg|  |  | Russia | Place of Birth |

Here we define the thesaurus of places
___

### Semantic Types

#### Place_URI
The URI for places.
See the `PyTransform` in [[WebConGeography]]

This same URI was mapped to `E53_Place` in [[WebConGeography]].
Here we are defining the thesaurus so we map it to `skos:Concept`

*Mapping* `classLink` of `skos:Concept`

#### PlaceLabel
This column, defined using a `PyTransform` is the concatenation of the city, county, state and country columns, and is used to define the `skos:prefLabel` of our `skos:Concept`

*PyTransform* 
```
label = ""
appendComma = None
if getValue("City") :
    label = getValue("City")
    appendComma = True
if getValue("County") :
    if appendComma :
        label = label + ", "
    label = label + getValue("County")
    appendComma = True
if getValue("State") :
    if appendComma :
        label = label + ", "
    label = label + getValue("State")
    appendComma = True
if getValue("Country") :
    if appendComma :
        label = label + ", "
    label = label + getValue("Country")
    appendComma = True
return label
```
*Mapping* `skos:prefLabel` of `Concept1`

#### Scheme_URI
This column, defined using `AddColumn` holds the URI of the place concept scheme `thesauri/place`

*Mapping* `classLink` of `ConceptScheme1`

### Object Properties

Source `Concept1` property  `skos:inScheme`  target `skos:ConceptScheme1`

