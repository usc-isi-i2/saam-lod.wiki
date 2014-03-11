### Sample Data

```
ObjectID,ComponentID,ComponentNumber,HomeLocationID,CurLocationID,CurSite,CurRoom,CurUnitType,CurUnitNumber,CurUnitPosition,CurLevel,CurContainer,TempFlag,TempText,TempTicklerDate,TransCodeID,TransDate,Handler,PrevLocationID,PrevSite,PrevRoom,PrevUnitType,PrevUnitNumber,PrevUnitPostion,PrevLevel,PrevContainer,Description
1500,1500,1975.19.7,13946,13946,GA,D-42,,,,0,,0,inv.,1900-01-01 00:00:00,3,1999-05-26 00:00:00,,5780,HISTORICAL LOCATION,,,,,,,
1746,1746,1969.190,-1,6752,ML,,,,,0,,1,ML2024:Hereford Post Office,1900-01-01 00:00:00,1,1981-12-11 00:00:00,O H,5780,HISTORICAL LOCATION,,,,,,,
```


ObjectID | ComponentID | ComponentNumber | HomeLocationID | CurLocationID | CurSite | CurRoom | CurUnitType | CurUnitNumber | CurUnitPosition | CurLevel | CurContainer | TempFlag | TempText | TempTicklerDate | TransCodeID | TransDate | Handler | PrevLocationID | PrevSite | PrevRoom | PrevUnitType | PrevUnitNumber | PrevUnitPostion | PrevLevel | PrevContainer | Description
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
1500 | 1500 | 1975.19.7 | 13946 | 13946 | GA | D-42 |  |  |  | 0 |  | 0 | inv. | 1900-01-01 00:00:00 | 3 | 1999-05-26 00:00:00 |  | 5780 | HISTORICAL LOCATION |  |  |  |  |  |  | 
1746 | 1746 | 1969.190 | -1 | 6752 | ML |  |  |  |  | 0 |  | 1 | ML2024:Hereford Post Office | 1900-01-01 00:00:00 | 1 | 1981-12-11 00:00:00 | O H | 5780 | HISTORICAL LOCATION |  |  |  |  |  |  |  |  |

* Note: Web uses the columns "ObjectId", "Cursite", "CurRoom" and "Description". We think the column named ComponentNumber refers to object number. We ignore other columns.

---

### Semantic Types

#### Object_URI
*PyTransform* 
```
return "object/"+getValue("ComponentNumber")
```

*Mapping* `classLink` of `E22_Man-Made_Object1`

#### Location_URI
*PyTransform* 
```
if getValue("CurSite") or getValue("CurRoom"):
    return getValue("Object_URI")+"/location"
else:
    return ""
```
*Mapping* `classLink` of `E53_Place1`

#### LocationLabel
*PyTransform* 
```
site=""
if getValue("CurSite"):
    site="CurSite:"+getValue("CurSite")
    if getValue("CurRoom"):
        site=site+", CurRoom:"+getValue("CurRoom")
else:
    if getValue("CurRoom"):
         site="CurRoom:"+getValue("CurRoom")
return site
```


deleted:
```
* We model the location as `E53_Place` which seem to be the 5-digit numbers that appear in `HomeLocationID` and `CurLocationID`, so we make location URIs out of these numbers.
* Use `CurLocationId` to represent the location of the object in the museuem.
* Should we filter out locations if the `CurSite` is something other than `GA`?
CurSite, CurRoom
Sounds like we should define thesauri for the different types of locations that we are going to have such as geographical-places (cities, states, countries) and museum-galleries. 
We need an `E55_Type` or something like it to distinguish the types of locations and be able to store the gallery and room number.
We should look for examples from the British Museum or from the Yale data.
```

### Object Properties

source `E22_Man-Made_Object1` property `P55_has_current_location` target `E53_Place1`

source `E53_Place1` property `P3_has_note` target `column "Description"`

source `E53_Place1` property `rdfs:label` target `column "LocationLabel"`

### RDF Example
```
<object/1975.19.7> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E22_Man-Made_Object> .
<object/1975.19.7> <http://www.cidoc-crm.org/cidoc-crm/P55_has_current_location> <object/1975.19.7/location> .
<object/1975.19.7/location> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E53_Place> .
<object/1975.19.7/location> <http://www.w3.org/2000/01/rdf-schema#label> "CurSite:GA, CurRoom:D-42" .
```

### Question
* Web uses the columns "ObjectId", "Cursite","Curroom" and "Description". We ignored other columns by now.  Are there other columns need to be added? The following is an example from British Museum.
```
<crm:E53_Place rdf:about="http://collection.britishmuseum.org/id/object/EOC3130/location">
	<rdfs:label>The British Museum: Gallery G24</rdfs:label>
</crm:E53_Place>
```