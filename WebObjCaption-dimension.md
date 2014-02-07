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
2.In the table, the values of the column named label are empty.  Is it useful?
3. 