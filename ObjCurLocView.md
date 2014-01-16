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
return "http://collection.americanart.si.edu/id/object/" \
  +getValue("ComponentNumber")
```

*Mapping* `classLink` of `E22_Man-Made_Object1`

* We should be consistent and use Object_URI for the new column for all object URIs. 
* Also, we should define the URI in terms of `ObjectID` rather than accession number. The reason is that not all tables have accession number.

#### Location
*PyTransform* 
```
return "http://collection.americanart.si.edu/id/object/" \
  +getValue("ComponentNumber") \
  +"/location"
```

*Mapping* `classLink` of `E53_Place1`


### Object Properties

source `E22_Man-Made_Object1` property `P55_has_current_location` target `E53_Place1`