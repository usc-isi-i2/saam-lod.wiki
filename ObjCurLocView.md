### Sample Data

```
ObjectID,ComponentID,ComponentNumber,HomeLocationID,CurLocationID,CurSite,CurRoom,CurUnitType,CurUnitNumber,CurUnitPosition,CurLevel,CurContainer,TempFlag,TempText,TempTicklerDate,TransCodeID,TransDate,Handler,PrevLocationID,PrevSite,PrevRoom,PrevUnitType,PrevUnitNumber,PrevUnitPostion,PrevLevel,PrevContainer,Description
1500,1500,1975.19.7,13946,13946,GA,D-42,,,,0,,0,inv.,1900-01-01 00:00:00,3,1999-05-26 00:00:00,,5780,HISTORICAL LOCATION,,,,,,,
1746,1746,1969.190,-1,6752,ML,,,,,0,,1,ML2024:Hereford Post Office,1900-01-01 00:00:00,1,1981-12-11 00:00:00,O H,5780,HISTORICAL LOCATION,,,,,,,
```


ObjectID | ComponentID | ComponentNumber | HomeLocationID | CurLocationID | CurSite | CurRoom | CurUnitType | CurUnitNumber | CurUnitPosition | CurLevel | CurContainer | TempFlag | TempText | TempTicklerDate | TransCodeID | TransDate | Handler | PrevLocationID | PrevSite | PrevRoom | PrevUnitType | PrevUnitNumber | PrevUnitPostion | PrevLevel | PrevContainer | Description
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- 
1500 | 1500 | 1975.19.7 | 13946 | 13946 | GA | D-42 |  |  |  | 0 |  | 0 | inv. | 1900-01-01 00:00:00 | 3 | 1999-05-26 00:00:00 |  | 5780 | HISTORICAL LOCATION |  |  |  |  |  |  | 
1746 | 1746 | 1969.190 | -1 | 6752 | ML |  |  |  |  | 0 |  | 1 | ML2024:Hereford Post Office | 1900-01-01 00:00:00 | 1 | 1981-12-11 00:00:00 | O H | 5780 | HISTORICAL LOCATION |  |  |  |  |  |  | 

Note: the CSV file for this table is messed up and the columns do not line up.

---
### Semantic Types

#### Object
*PyTransform* 
```
return "/object/"+getValue("ObjectID")
```

*Mapping* `classLink` of `E22_Man-Made_Object1`

* We should be consistent and use Object_URI for the new column for all object URIs. 
* Also, we should define the URI in terms of `ObjectID` rather than accession number. The reason is that not all tables have accession number.

#### Location
*PyTransform* 
```
return "/location/"+getValue("CurLocationId")
```

*Mapping* `classLink` of `E53_Place1`

* We model the location as `E53_Place` which seem to be the 5-digit numbers that appear in `HomeLocationID` and `CurLocationID`, so we make location URIs out of these numbers.
* Use `CurLocationId` to represent the location of the object in the museuem.
* Should we filter out locations if the `CurSite` is something other than `GA`?

### CurSite, CurRoom

Sounds like we should define thesauri for the different types of locations that we are going to have such as geographical-places (cities, states, countries) and museum-galleries. 
We need an `E55_Type` or something like it to distinguish the types of locations and be able to store the gallery and room number.

We should look for examples from the British Museum or from the Yale data.


### Object Properties

source `E22_Man-Made_Object1` property `P55_has_current_location` target `E53_Place1`