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

Note: 
* Geographical data for all artists. There are four types of ConGeoCode: Place of Birth, Place of Death, Associated Place, Last Known Residence.
* http://collection.britishmuseum.org/resource?uri=http%3A%2F%2Fcollection.britishmuseum.org%2Fid%2Fplace%2Fx17904

___

### Semantic Types
#### PersonInstitution_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")
```
*Mapping* `classLink` of `E21_Person1 `

#### Death_URI
*PyTransform* 
```
if getValue("ConGeoCode").find("Death")>=0:
    return  getValue("PersonInstitution_URI")+"/"+"death"
```
*Mapping* `classLink` of `E69_Death1 `

#### Birth_URI
*PyTransform* 
```
if getValue("ConGeoCode").find("Birth")>=0:
    return  getValue("PersonInstitution_URI")+"/"+"birth"
```
*Mapping* `classLink` of `E67_Birth1`

#### Associate_URI
*PyTransform* 
```
if getValue("ConGeoCode").find("Associate")>=0:
    return  getValue("PersonInstitution_URI")+"/"+"associatedevent"
```
*Mapping* `classLink` of `E5_Event1`

#### Place_URI
The places will be defined in a Thesaurus. In this mapping we only generate the thesaurus entry URI.

*PyTransform* 
Pedro replaced transform by the following so each place gets a unique URI.
Also, previous code gives error when a cell is empty.
```
uri = "thesauri/place/"
country = getValue("Country") if getValue("Country") else "unknown"
uri = uri+country+"/"
state = getValue("State") if getValue("State") else "unknown"
uri = uri+state+"/"
county = getValue("County") if getValue("County") else "unknown"
uri = uri+county+"/"
city = getValue("City") if getValue("City") else "unknown"
uri = uri+city
return uri.replace(" ","")
```

Old definition:
```
city=getValue("City").replace(" ","-")
county=getValue("County").replace(" ","-")
state=getValue("State").replace(" ","-")
country=getValue("Country").replace(" ","-")
if len(city)>=1:
    return "thesauri/place/"+city
if len(county)>=1:
    return "thesauri/place/"+county
if len(state)>=1:
    return "thesauri/place/"+state
if len(country)>=1:
    return "thesauri/place/"+country
```
*Mapping* `classLink` of `E53_Place1 `

#### ResidencePlace_URI
THe URI for the place of residence is the same URI as Place_URI, except that we make it blank for all rows, except the ones marked as `Place of Residence` in the `ConGeoCode`
*PyTransform* 
```
if getValue("ConGeoCode").find("Residence")>=1:
    return getValue("Place_URI")
```
*Mapping* `classLink` of `E53_Place2`


### Thesauri
#### place 
*Definition Example*
```
<rdf:Description rdf:about="http://collection.americanart.si.edu/id/thesauri/thesauri/place/thesauri/place/Massachusetts">
	<rdf:type rdf:resource="http://www.w3.org/2008/05/skos#Concept"/>
	<inScheme xmlns="http://www.w3.org/2008/05/skos#" rdf:resource="http://collection.americanart.si.edu/id/thesauri/thesauri/place"/>
	<rdf:type rdf:resource="http://www.cidoc-crm.org/cidoc-crm/E53_Place"/>
	<P2_has_type xmlns="http://www.cidoc-crm.org/cidoc-crm/" rdf:resource="http://collection.americanart.si.edu/id/thesauri/thesauri/placetype/State"/>
        <P88i_forms_part_of xmlns="http://www.cidoc-crm.org/cidoc-crm/" rdf:resource="http://collection.americanart.si.edu/id/thesauri/thesauri/place/United-States"/>
	<broader  xmlns="http://www.w3.org/2008/05/skos#" rdf:resource="http://collection.americanart.si.edu/id/thesauri/thesauri/place/United-States"/>
	<prefLabel>Massachusetts</prefLabel>
</rdf:Description>
```

```
<rdf:Description rdf:about="http://collection.americanart.si.edu/id/thesauri/thesauri/place/thesauri/place/United-States">
	<rdf:type rdf:resource="http://www.w3.org/2008/05/skos#Concept"/>
	<inScheme xmlns="http://www.w3.org/2008/05/skos#" rdf:resource="http://collection.americanart.si.edu/id/thesauri/thesauri/place"/>
	<rdf:type rdf:resource="http://www.cidoc-crm.org/cidoc-crm/E53_Place"/>
	<P2_has_type xmlns="http://www.cidoc-crm.org/cidoc-crm/" rdf:resource="http://collection.americanart.si.edu/id/thesauri/thesauri/placetype/Country"/>
	<topConceptOf xmlns="http://www.w3.org/2008/05/skos#" rdf:resource="http://collection.americanart.si.edu/id/thesauri/thesauri/place"/>
	<prefLabel>United States</prefLabel>
</rdf:Description>
```

*Distinct Values*
```
```

Note: We need to define places that appears in the table, that include city,county,states and country.For example, a city is a place, and is a part of a county.

#### placetype 
*Definition Example*
```
<crm:E55_Type rdf:about="http://collection.americanart.si.edu/id/thesauri/placetype/City">
  <rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
  <skos:inScheme rdf:resource="http://collection.americanart.si.edu/id/placetype"/>
  <skos:prefLabel>City</skos:prefLabel>
</crm:E55_Type>
```

*Distinct Values*
```
City
County
State
Country
```

### Object Properties

Source `E21_Person1` property  `P74_has_current_or_former_residence`  target `E53_Place2`

Source `E21_Person1` property  `P98i_was_born`  target `E67_Birth1`

Source `E21_Person1` property  `P100i_died_in`  target `E69_Death1`

Source `E21_Person1` property  `P69_is_associated_with`  target `E5_Event1`

Source `E5_Event1` property  `P7_took_place_at`  target `E53_Place1`

Source `E67_Birth1` property  `P7_took_place_at`  target `E53_Place1`

Source `E69_Death1` property  `P7_took_place_at`  target `E53_Place1`
