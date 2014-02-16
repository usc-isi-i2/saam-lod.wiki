### Sample Data

```
HeightCM,HeightIN,WidthCM,WidthIN,DepthCM,DepthIN,DiamCM,DiamIN,LenCM,LenIN,Label,Element,ObjID,WeightCM,	WeightIN,Method,Description,ISN,ObjectID,objectnumber
58.1025,22.875,40.64,16,0,0,0,0,0,0,sheet,2,0,0,NULL,NULL,2,35,	1962.8.76
```


HeightCM | HeightIN | WidthCM | WidthIN | DepthCM | DepthIN | DiamCM | DiamIN | LenCM | LenIN | Label | Element | ObjID | WeightCM | 	WeightIN | Method | Description | ISN | ObjectID | objectnumber
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |--- | --- | --- | --- | --- | --- |--- | 
58.1025 | 22.875 | 40.64 | 16 | 0 | 0 | 0 | 0 | 0 | 0 | | sheet | 2 | 0 | 0 | NULL | NULL | 2 | 35 | 1962.8.76
78.74 | 31 | 70.8025 | 27.875 | 0 | 0 | 0 | 0 | 0 | 0 | |sheet | 3 | 0 | 0 | NULL | NULL | 3 | 50 | 1986.62 |

Note: 
1.The initial table does not include the column named "objectnumber". We create a view named WebObjDimensions_view to add this column. 
```
    SELECT cbev2.WebObjCaption.objectnumber, cbev2.WebObjDimensions.*
    FROM  cbev2.WebObjDimensions LEFT OUTER JOIN cbev2.WebObjCaption 
    ON cbev2.WebObjDimensions.ObjectID = cbev2.WebObjCaption.ObjectID
```
2. In order to make the model simple, we create another view named WebObjDimensionsSplit_view. We delete rows  that their dimension values are zero.
```
SELECT 'HeightCM' AS type, objectnumber, HeightCM AS value, Label, Element, ObjID, Method, dbo.WebObjDimensions_view.Description, ISN, ObjectID
FROM  dbo.WebObjDimensions_view
WHERE HeightCM > 0
UNION ALL
SELECT 'WidthCM' AS type, objectnumber, WidthCM AS value, Label, Element, ObjID, Method, dbo.WebObjDimensions_view.Description, ISN, ObjectID
FROM  dbo.WebObjDimensions_view
WHERE WidthCM > 0
UNION ALL
SELECT 'DepthCM' AS type, objectnumber, DepthCM AS value, Label, Element, ObjID, Method, dbo.WebObjDimensions_view.Description, ISN, ObjectID
FROM  dbo.WebObjDimensions_view
WHERE DepthCM > 0
UNION ALL
SELECT 'DiamCM' AS type, objectnumber, DiamCM AS value, Label, Element, ObjID, Method, dbo.WebObjDimensions_view.Description, ISN, ObjectID
FROM  dbo.WebObjDimensions_view
WHERE DiamCM > 0
UNION ALL
SELECT 'LenCM' AS type, objectnumber, LenCM AS value, Label, Element, ObjID, Method, dbo.WebObjDimensions_view.Description, ISN, ObjectID
FROM  dbo.WebObjDimensions_view
WHERE LenCM > 0
UNION ALL
SELECT 'WeightCM' AS type, objectnumber, WeightCM AS value, Label, Element, ObjID, Method, dbo.WebObjDimensions_view.Description, ISN, ObjectID
FROM  dbo.WebObjDimensions_view
WHERE WeightCM > 0
UNION ALL
SELECT 'HeightIN' AS type, objectnumber, HeightIN AS value, Label, Element, ObjID, Method, dbo.WebObjDimensions_view.Description, ISN, ObjectID
FROM  dbo.WebObjDimensions_view
WHERE HeightIN > 0
UNION ALL
SELECT 'WidthIN' AS type, objectnumber, WidthIN AS value, Label, Element, ObjID, Method, dbo.WebObjDimensions_view.Description, ISN, ObjectID
FROM  dbo.WebObjDimensions_view
WHERE WidthIn > 0
UNION ALL
SELECT 'DepthIN' AS type, objectnumber, DepthIN AS value, Label, Element, ObjID, Method, dbo.WebObjDimensions_view.Description, ISN, ObjectID
FROM  dbo.WebObjDimensions_view
WHERE DepthIN > 0
UNION ALL
SELECT 'DiamIN' AS type, objectnumber, DiamIN AS value, Label, Element, ObjID, Method, dbo.WebObjDimensions_view.Description, ISN, ObjectID
FROM  dbo.WebObjDimensions_view
WHERE DiamIn > 0
UNION ALL
SELECT 'LenIN' AS type, objectnumber, LenIN AS value, Label, Element, ObjID, Method, dbo.WebObjDimensions_view.Description, ISN, ObjectID
FROM  dbo.WebObjDimensions_view
WHERE LenIn > 0
UNION ALL
SELECT 'WeightIN' AS type, objectnumber, WeightIN AS value, Label, Element, ObjID, Method, dbo.WebObjDimensions_view.Description, ISN, ObjectID
FROM  dbo.WebObjDimensions_view
WHERE WeightIN > 0
```
The sample data of the view:

type | objectnumber | value |  Label | Element | ObjID | Method | Description | ISN | ObjectID | 
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
HeightCM | 1962.8.76 | 58.1025 | | sheet | 2 |  | NULL | NULL | 2 | 35 
HeightIN | 1986.62 | 31 |  |sheet | 3 |  | NULL | NULL | 3 | 50 | 

distinct type: HeightCM,WidthCM,DepthCM,DiamCM,LenCM,WeightCM,HeightIN,WidthIN,DepthIN,DiamIN,LenIN,WeightIN

3.In this table, the values of the column named label are empty.  We ignored them. Are they used? Do they need to be included in the model? 

4.We don't know the meanings of the following columns: ObjId, ISN. Do they need to be included in the model? We ignored them.

5.The column named method has three distinct values, which are NULL,sight ,and approx. Do they need to be included in the model? We ignored them.

6.The column named element has several distinct values, which are:
```
mount
image
frame
overall_1
image_1
plate
overall
base
overall_3
overall_2
mount_1
sheet_1
frame_1
overall_6
overall_5
overall_4
base_1
overall_8
overall_7
image_1_2
plate_2
plate_1
overall_16
overall_15
overall_14
overall_13
overall_12
overall_11
overall_10
overall_9
```
What are the meanings of these values? Do we need to define thesauri for them?


### Semantic Types
#### Object_URI
*PyTransform* 
```
return "object/"+getValue("objectnumber")
```
*Mapping* `classLink` of `E22_Man-Made_Object1`

#### HeightCM_URI
*PyTransform* 
```
return "object/"+getValue("objectnumber")+"/dimension/height/cm"
```
*Mapping* `classLink` of `E54_Dimension1`

#### HeightType_URI
*Value* 
```
thesauri/dimension/height
```
*Mapping* `classLink` of `E55_Type1`

#### UnitCentimeter_URI
*Value* 
```
http://qudt.org/vocab/unit#Centimeter
```
*Mapping* `classLink` of `E58_Measurement_Unit1`

#### UnitInch_URI
*Value* 
```
http://qudt.org/vocab/unit#Inch
```
*Mapping* `classLink` of `E58_Measurement_Unit2`

#### HeightIN_URI
*PyTransform* 
```
return "object/"+getValue("objectnumber")+"/dimension/height/in"
```
*Mapping* `classLink` of `E54_Dimension2`

Note: 
* There are URIs for HeightCM,HeightIN, WidthCM ,WidthIN, DepthCM,DepthIN ,DiamCM , DiamIN , LenCM, LenIN, WeightCM,WeightIN. We list the URIs for  HeightCM and HeightIN. The URIs for others are like these. 
* The URI for HeightType_URI is listed. The URIs for WdithType_URI, DepthType_URI, DiamType_URI, LenType_URI,WeightType_URI are like it. Their values are:
```
thesauri/dimension/width
thesauri/dimension/depth
thesauri/dimension/diamerter
thesauri/dimension/length
thesauri/dimension/weight
```
#### _URI
*PyTransform* 
```

```
*Mapping* `classLink` of ``


### Thesauri
#### dimension
*Definition Example*
```
   <crm:E55_Type rdf:about="http://collection.britishmuseum.org/id/thesauri/dimension/weight">
      <rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
      <skos:inScheme rdf:resource="http://collection.britishmuseum.org/id/thesauri/dimension"/>
      <skos:prefLabel>weight</skos:prefLabel>
    </crm:E55_Type>
```

*Distinct Values*
```
height
width
depth
diamerter
length
weight
```

### Object Properties

Source `E22_Man-Made_Object1` property  ` P43_has_dimension`  target ` E54_Dimension1 `

Source `E22_Man-Made_Object1` property  ` P43_has_dimension`  target ` E54_Dimension2`

Source `E22_Man-Made_Object1` property  ` P43_has_dimension`  target ` E54_Dimension3 `

Source `E22_Man-Made_Object1` property  ` P43_has_dimension`  target ` E54_Dimension4`

Source `E22_Man-Made_Object1` property  ` P43_has_dimension`  target ` E54_Dimension5 `

Source `E22_Man-Made_Object1` property  ` P43_has_dimension`  target ` E54_Dimension6`

Source `E22_Man-Made_Object1` property  ` P43_has_dimension`  target ` E54_Dimension7 `

Source `E22_Man-Made_Object1` property  ` P43_has_dimension`  target ` E54_Dimension8`

Source `E22_Man-Made_Object1` property  ` P43_has_dimension`  target ` E54_Dimension9 `

Source `E22_Man-Made_Object1` property  ` P43_has_dimension`  target ` E54_Dimension10`

Source `E22_Man-Made_Object1` property  ` P43_has_dimension`  target ` E54_Dimension11`

Source `E22_Man-Made_Object1` property  ` P43_has_dimension`  target ` E54_Dimension12`

Source `E54_Dimension1` property  ` P90_has_value`  target `column "HeightCM" <XMLSchema#double> `

Source `E54_Dimension1` property  ` P91_has_unit`  target `  E58_Measurement_Unit1 .

Source `E54_Dimension1` property  ` P2_has_type`  target ` thesauri/dimension/height> `

Source `E54_Dimension2` property  ` P2_has_type`  target ` thesauri/dimension/height> `

Source `E54_Dimension2` property  ` P90_has_value`  target `column "HeightIN" <XMLSchema#double> `

Source `E54_Dimension2` property  ` P91_has_unit`  target ` E58_Measurement_Unit2 `

### RDF Example
```
  <crm:E22_Man-Made_Object rdf:about="http://collection.americanart.si.edu/id/object/1950.4.18
    <crm:P43_has_dimension rdf:resource="http://collection.americanart.si.edu/id/object/1950.4.18/height/inch"/>
    <crm:P43_has_dimension rdf:resource="http://collection.americanart.si.edu/id/object/1950.4.18/height/cm"/>
    <crm:P43_has_dimension rdf:resource="http://collection.americanart.si.edu/id/object/1950.4.18/width/inch"/>
	<crm:P43_has_dimension rdf:resource="http://collection.americanart.si.edu/id/object/1950.4.18/width/cm"/>
	<crm:P43_has_dimension rdf:resource="http://collection.americanart.si.edu/id/object/1950.4.18/depth/inch"/>
	<crm:P43_has_dimension rdf:resource="http://collection.americanart.si.edu/id/object/1950.4.18/depth/cm"/>
   </crm:E22_Man-Made_Object>
	
  <crm:E54_Dimension rdf:about="http://collection.americanart.si.edu/id/object/1950.4.18/height/cm">
	<crm:P2_has_type rdf:resource="http://collection.britishmuseum.org/id/thesauri/dimension/height"/>
	<crm:P90_has_value rdf:datatype="http://www.w3.org/2001/XMLSchema#double">11.7475</crm:P90_has_value>
	<crm:P91_has_unit rdf:resource="http://qudt.org/vocab/unit#Centimeter"/>
  </crm:E54_Dimension>

  <crm:E55_Type rdf:about="http://collection.britishmuseum.org/id/thesauri/dimension/height">
	<rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
	<skos:inScheme rdf:resource="http://collection.britishmuseum.org/id/thesauri/dimension"/>
	<skos:prefLabel>Height</skos:prefLabel>
  </crm:E55_Type>
```