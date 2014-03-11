### Sample Data

```
Nationality
"American"
"Australian"																																																																																																																																																																																																																																																	
```
Nationality |
--- | 
American |
American? |
Australian |

Note: We created a view to extract distinct nationalities from table WebConstituents. This table is used to generate nationality thesaurus. 

___


### Model ScreenShot
[Click here to view the model screenshot](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/dbo.Nationality_view[)

### Semantic Types
#### NationalityThesauri_URI
*PyTransform* 
```
n=getValue("Nationality")
if n.find("Unknown")>=0:
    return ""
else:
    n=n.replace("(","").replace(")","").replace(" ","-").replace("?","")
    return "thesauri/nationality/"+n
```
*Mapping* `classLink` of `E55_Type1`

#### NationalityThesauri_Same1_URI
*PyTransform* 
```
return getValue("NationalityThesauri_URI")
```
*Mapping* `classLink` of `skos:Concept1`

#### NationalityThesauri_Same2_URI
*PyTransform* 
```
return getValue("NationalityThesauri_URI")
```
*Mapping* `classLink` of `E74_Group1`

#### NationalityInScheme_URI
*Value* 
```
thesauri/nationality
```
*Mapping* `classLink` of `skos:ConceptScheme1`

### Object Properties

Source `E55_Type1` property `skos:prefLabel` target `column "NationalityLabel"`

Source `E55_Type1` property `skos：inScheme` target  `skos:ConceptScheme1`

Source `E74_Group1` property `skos：inScheme` target  `skos:ConceptScheme1`

Source `skos：Concept1` property `skos#topConceptOf` target  `skos:ConceptScheme1`

#### NationalityLabel
*PyTransform* 
```
n=getValue("Nationality")
n=n.replace("?","")
return n
```

### RDF Example
```
<thesauri/nationality/American> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E55_Type> .
<thesauri/nationality/American> <http://www.w3.org/2008/05/skos#inScheme> <thesauri/nationality> .
<thesauri/nationality/American> <http://www.w3.org/2008/05/skos#prefLabel> "American" .
<thesauri/nationality/American> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E74_Group> .
<thesauri/nationality/American> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2008/05/skos#Concept> .
<thesauri/nationality/American> <http://www.w3.org/2008/05/skos#topConceptOf> <thesauri/nationality> .
<thesauri/nationality> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2008/05/skos#ConceptScheme> .
```