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
* A person may has several associated places. Should we need to design URI like `object/***/associateevent/1`? At this time, we used `object/***/assoicateevent/`
* http://collection.britishmuseum.org/resource?uri=http%3A%2F%2Fcollection.britishmuseum.org%2Fid%2Fplace%2Fx17904
* There are 149 records that their country values are  null. We added right values to the table.
```
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='California'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Arkansas'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Colorado'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Connecticut'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='District of Columbia'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Florida'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Hawaii'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Illinois'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Indiana'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Kansas'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Kentucky'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Louisiana'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Maine'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Maryland'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Massachusetts'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Michigan'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Minnesota'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Mississippi'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Missouri'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='New Hampshire'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='New Jersey'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='New Mexico'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='New York'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='North Carolina'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Ohio'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Oregon'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Pennsylvania'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Rhode Island'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Tennessee'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Texas'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Vienna'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Virginia'
UPDATE cbev2.WebConGeography SET country = 'United States' WHERE state='Washington'
UPDATE cbev2.WebConGeography SET country = 'Italian' WHERE city='Ferrara' and ConstituentID=4818
UPDATE cbev2.WebConGeography SET country = 'Italian' WHERE state='Venice' and ConstituentID=6527
UPDATE cbev2.WebConGeography SET country = 'German' WHERE city='Soest' and ConstituentID=6463
```
There are still three records that we don't know their Countries. They are: (5747,Santa Cruz,NULL,NULL,NULL,	Associated Place),(30159,Santo Domingo,Dominican Republic,NULL,NULL,Place of Birth),(87,Taiwan,NULL,Null,Place of Birth)
___

### Model Screenshot
[Click here to view the screenshot](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/WebConGeography-jane.png)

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
else:
   return ""
```
*Mapping* `classLink` of `E69_Death1 `

#### Birth_URI
*PyTransform* 
```
if getValue("ConGeoCode").find("Birth")>=0:
    return  getValue("PersonInstitution_URI")+"/"+"birth"
else:
   return ""
```
*Mapping* `classLink` of `E67_Birth1`

#### Associate_URI
*PyTransform* 
```
if getValue("ConGeoCode").find("Associate")>=0:
    return  getValue("PersonInstitution_URI")+"/"+"associateevent"
else:
   return ""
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

Jane modified the transform by the following so they are consistency with the thesauri and each place gets a unique URI.
```
if getValue("City"):
    city=getValue("City")
else:
    city="none" 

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

countryuri=country.replace(" ","-").replace(".","").replace(",","")
stateuri=state.replace(" ","-").replace(".","").replace(",","")+"_"+countryuri
countyuri=county.replace(" ","-").replace(".","").replace(",","")+"_"+stateuri
cityuri=city.replace(" ","-").replace(".","").replace(",","")+"_"+countyuri

if city.find("none")<0:
    return "thesauri/place/"+cityuri
if county.find("none")<0:
    return "thesauri/place/"+countyuri
if state.find("none")<0:
    return "thesauri/place/"+stateuri
if country.find("none")<0:
    return "thesauri/place/"+countryuri

return ""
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
else:
    return ""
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

### RDF Example
```
<person-institution/2> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E21_Person> .
<person-institution/2/death> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E69_Death> .
<person-institution/2> <http://www.cidoc-crm.org/cidoc-crm/P100i_died_in> <person-institution/2/death> .
<person-institution/2/death> <http://www.cidoc-crm.org/cidoc-crm/P7_took_place_at> <thesauri/place/Gloucester_none_Massachusetts_United-States> .
<thesauri/place/Gloucester_none_Massachusetts_United-States> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E53_Place> .

<person-institution/2> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E21_Person> .
<person-institution/2/birth> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E67_Birth> .
<person-institution/2> <http://www.cidoc-crm.org/cidoc-crm/P98i_was_born> <person-institution/2/birth> .
<thesauri/place/St-Petersburg_none_none_Russia> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E53_Place> .
<person-institution/2/birth> <http://www.cidoc-crm.org/cidoc-crm/P7_took_place_at> <thesauri/place/St-Petersburg_none_none_Russia> .
```