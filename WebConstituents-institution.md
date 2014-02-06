### Sample Data

```
ConstituentID,AlphaSort,DisplayName,BeginDate,EndDate,DisplayDate,Code,Nationality,ConstituentType
534,"John T. Bowen and Company", "John T. Bowen and Company",1801,2001,"n.d.","Candidate","American","Institution"
```

ConstituentID | AlphaSort | DisplayName | BeginDate | EndDate | DisplayDate | Code | Nationality | ConstituentType
--- | --- | --- | --- | --- | --- | --- | --- | --- |
534 | John T. Bowen and Company | John T. Bowen and Company | 1801 | 2001 | n.d. | Candidate | American | Institution |
863 | Childs and Inman | Childs and Inman | 1730 | 1935 | active ca. 1830-ca. 1835 | Provisional | American | Institution |


Note: We create a view named WebConstituents-institution_view to extract institutions data from the table WebConstituents. The columns FirstName, LastName, Suffix, and NameTitle are ignored. And only one record has values of FirstName and LastName, which is about "Edward Lambert". Is it an individual or an institution?