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

2.In this table, the values of the column named label are empty.  Is it used? Do it need to be included in the model?

3.We don't know the meanings of the following columns: ObjId, ISN. Do they need to be included in the model?

4.The column named method has three distinct values, which are NULL,sight ,and approx. Do they need to be included in the model?

5.The column named element has several distinct values, which are:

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

What are the meanings of these values? Do we need to define thesauri for them?
```
SELECT cbev2.WebObjCaption.objectnumber, cbev2.WebObjDimensions.*
FROM  cbev2.WebObjDimensions LEFT OUTER JOIN cbev2.WebObjCaption 
ON cbev2.WebObjDimensions.ObjectID = cbev2.WebObjCaption.ObjectID
```