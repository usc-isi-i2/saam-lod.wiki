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

Note: 
* We write a program to extract different place from the database. Because there are different cities that have the same name. 
* Some places data are not complete. For example,  country name  of some place are blank, but the same place in other rows has country name. We added these data by manual. We only added countries at this time.
* Some city names has Unrecognized characters in the final RDF file.
* It is difficult to represent the border concept when there are blank values(county,state,country) in Karma. We describe the model of this table in the following. But  if there are bank values, the broader  relationship will missing. For example, (Villanova,NULL,Pennsylvania,United States), "Pennsylvania is broader than Villanava" will not record d in the final RDF file. We can modify this model to fix this problem, but it will make the model become very complicate.
* At last we wrote a program to create the RDF file that include the definitions of all places(city,county,state,country). 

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


###edit by Jane
[click here to view the model screenshot](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/thesauri-place.PNG)

#### City_URI
*PyTransform* 
```
if getValue("City"):
    city=getValue("City")
else:
    return ""

if getValue("County"):
    county=getValue("County")
else:
    county="none"

if getValue("State"):
    state=getValue("State")
else:
    state="none"

if getValue("Country"):
    country=getValue("Country")
else:
    country="none"

place=city+"_"+county+"_"+state+"_"+country
place=place.replace(" ","-").replace(".","").replace(",","")

return "thesauri/place/"+place
```
*Mapping* `classLink` of `E53_Place1`

#### County_URI
*PyTransform* 
```
if getValue("County"):
    county=getValue("County")
else:
    return ""

if getValue("State"):
    state=getValue("State")
else:
    state="none"

if getValue("Country"):
    country=getValue("Country")
else:
    country="none"

place=county+"_"+state+"_"+country
place=place.replace(" ","-").replace(".","").replace(",","")

return "thesauri/place/"+place
```
*Mapping* `classLink` of `E53_Place2`

#### State_URI
*PyTransform* 
```
if getValue("State"):
    state=getValue("State")
else:
    return ""

if getValue("Country"):
    country=getValue("Country")
else:
    country="none"

place=state+"_"+country
place=place.replace(" ","-").replace(".","").replace(",","")

return "thesauri/place/"+place
```
*Mapping* `classLink` of `E53_Place3`

#### Country_URI
*PyTransform* 
```
if getValue("Country"):
    country=getValue("Country")
else:
    return ""

place=country.replace(" ","-").replace(".","").replace(",","")

return "thesauri/place/"+place

```
*Mapping* `classLink` of `E53_Place4`

#### CityType_URI
*Value* 
```
thesauri/placetype/City
```
*Mapping* `classLink` of `E55_Type1`

#### CountyType_URI
*Value* 
```
thesauri/placetype/County
```
*Mapping* `classLink` of `E55_Type2`


#### StateType_URI
*Value* 
```
thesauri/placetype/State
```
*Mapping* `classLink` of `E55_Type3`


#### CountryType_URI
*Value* 
```
thesauri/placetype/Country
```
*Mapping* `classLink` of `E55_Type4`

#### PlaceInScheme_URI
*value* 
```
thesauri/place
```
*Mapping* `classLink` of `skos:ConceptScheme1`

#### City_Same_URI
*PyTransform* 
```
return getValue("City_URI")
```
*Mapping* `classLink` of `Concept1`

#### County_Same_URI
*PyTransform* 
```
return getValue("County_URI")
```
*Mapping* `classLink` of `Concept2`

#### State_Same_URI
*PyTransform* 
```
return getValue("State_URI")
```
*Mapping* `classLink` of `Concept3`

#### Country_Same_URI
*PyTransform* 
```
return getValue("Country_URI")
```
*Mapping* `classLink` of `Concept4`


### Object Properties

Source `E53_Place1` property `P2_has_type` target `E55_Type1`

Source `E53_Place1` property `skos:prefLabe` target `column "City"`

Source `E53_Place1` property `P88i_forms_part_of` target `E53_Place2`

Source `Concept1` property  `skos:inScheme`  target `skos:ConceptScheme1`

Source `Concept1` property  `skos:broder`  target `Concept2`

Source `E53_Place2` property `P2_has_type` target `E55_Type2`

Source `E53_Place2` property `skos:prefLabe` target `column "County"`

Source `E53_Place2` property `P88i_forms_part_of` target `E53_Place3`

Source `Concept2` property  `skos:inScheme`  target `skos:ConceptScheme1`

Source `Concept2` property  `skos:broder`  target `Concept3`

Source `E53_Place3` property `P2_has_type` target `E55_Type3`

Source `E53_Place3` property `skos:prefLabe` target `column "State"`

Source `E53_Place3` property `P88i_forms_part_of` target `E53_Place4`

Source `Concept3` property  `skos:inScheme`  target `skos:ConceptScheme1`

Source `Concept3` property  `skos:broder`  target `Concept4`

Source `E53_Place4` property `P2_has_type` target `E55_Type4`

Source `E53_Place4` property `skos:prefLabe` target `column "Country"`

Source `Concept4` property  `skos:inScheme`  target `skos:ConceptScheme1`

Source `Concept4` property  `skos:topConceptOf`  target `ConceptShcheme1`


#### RDF Example
```
<rdf:Description rdf:about="http://collection.americanart.si.edu/id/thesauri/place">
   <rdf:type rdf:resource="http://www.w3.org/2008/05/skos#ConceptScheme"/>
</rdf:Description>

<!--City-->
<rdf:Description rdf:about="http://collection.americanart.si.edu/id/thesauri/place/Auver-sur-Oise_none_Siene-et-Oise_France">
    <rdf:type rdf:resource="http://www.w3.org/2008/05/skos#Concept"/>
    <rdf:type rdf:resource="http://www.cidoc-crm.org/cidoc-crm/E53_Place"/>
    <inScheme xmlns="http://www.w3.org/2008/05/skos#" rdf:resource="http://collection.americanart.si.edu/id/thesauri/place"/>
    <P2_has_type xmlns="http://www.cidoc-crm.org/cidoc-crm/" rdf:resource="http://collection.americanart.si.edu/id/thesauri/placetype/City"/>
    <preflabel>Auver-sur-Oise</preflabel>
    <broder xmlns="http://www.w3.org/2008/05/skos#" rdf:resource="http://collection.americanart.si.edu/id/thesauri/place/Siene-et-Oise_France"/>
</rdf:Description>

<!--State-->
<rdf:Description rdf:about="http://collection.americanart.si.edu/id/thesauri/place/Virgin-Islands_Danish-West-Indies">
   <rdf:type rdf:resource="http://www.w3.org/2008/05/skos#Concept"/>
   <rdf:type rdf:resource="http://www.cidoc-crm.org/cidoc-crm/E53_Place"/>
   <inScheme xmlns="http://www.w3.org/2008/05/skos#" rdf:resource="http://collection.americanart.si.edu/id/thesauri/place"/>
   <P2_has_type xmlns="http://www.cidoc-crm.org/cidoc-crm/" rdf:resource="http://collection.americanart.si.edu/id/thesauri/placetype/State"/>
   <preflabel>Virgin Islands</preflabel>
   <broader xmlns="http://www.w3.org/2008/05/skos#" rdf:resource="http://collection.americanart.si.edu/id/thesauri/place/Danish-West-Indies"/>
</rdf:Description>


```