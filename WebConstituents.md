### Sample Data

```
ConstituentID,AlphaSort,LastName,FirstName,DisplayName,BeginDate,EndDate,DisplayDate,Code,Nationality,Suffix,NameTitle,ConstituentType
2985,"Long, McKendree Robbins","Long", "McKendree Robbins","Rev. McKendree Robbins Long, Sr.",1888,1976,"born Statesville, NC 1888-died Statesville, NC 1976","Verified","American","Sr.","Rev.","Individual"
```

ConstituentID | AlphaSort | LastName | FirstName | DisplayName | BeginDate | EndDate | DisplayDate | Code | Nationality | Suffix | NameTitle | ConstituentType
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
2985|Long, McKendree Robbins | Long|McKendree Robbins | Rev. McKendree Robbins Long, Sr. | 1888 | 1976 |	born Statesville, NC 1888-died Statesville, NC 1976 | Verified | American | Sr. | Rev. | Individual
5640 | Brown, Evan Javan | Brown | Evan Javan | Evan Javan Brown, Sr. | 1897 | 1980 | born Buckhead, GA 1897-died NC 1980 | Verified | American | Sr. |  | Individual

Note: the initial table includes individuals and institutions. The column "ConstituentType" is used to distinguish a person from an institute. Because there are differences between them, so we create views to split the initial table into two. The column "ConstituentID" is used to identify a person or an institute, which is used in other tables. So we use PersonInstitution_URI as the class name in the new tables .

---
### Semantic Types
#### PersonInstitution_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")
```
#### PersonInstitutionIdentifier_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/id"
```
#### Code_URI
*PyTransform* 
```
return "thesauri/code/"+getValue("Code")
```

#### NationalityThesauri_URI
*PyTransform* 
```
return "thesauri/nationality/"+getValue("Nationality")
```

#### Appellation_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/appellation/1"
```
Note: Some people have many appellations, which are recorded in the table "WebConAltNames".The number after the appellation needs to be increased. How to realize it in Karma?

#### Birth_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/birth"
```

#### Death_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/death" 
```

#### BeginDate_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/birth/date"
```

#### EndDate_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/death/date"
```

