### Sample Data

```

```

Note:
* We are been told that the website only use DateDescription(BirthDate, DeathDate),DateBegSearch, DayBegSearch(for birthday),MonthBegSearch(for birthday). Do we need to model other columns?
* The Birth and Death dates are included in the table WebConstituents too. We prefer use the dates form the table WebCondates. We think it is more exact.

___


### Semantic Types
#### PersonInstitution_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")
```
*Mapping* `classLink` of `E21_Person1`


#### Birth_URI
*PyTransform* 
```
if getValue("DateDescription").find("Birth")>=0:
    return "person-institution/"+getValue("ConstituentID")+"/birth"
```
*Mapping* `classLink` of `E67_Birth1`

#### Death_URI
*PyTransform* 
```
if getValue("DateDescription").find("Death")>=0:
    return "person-institution/"+getValue("ConstituentID")+"/death"
```
*Mapping* `classLink` of `E69_Death1`

#### BeginDate_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/birth/date"
```
*Mapping* `classLink` of `E52_Time-Span1`

#### EndDate_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/death/date"
```
*Mapping* `classLink` of `E52_Time-Span2`


### Object Properties

Source `E21_Person1` property `P98i_was_born` target `E67_Birth1`

Source `E21_Person1` property `P100i_died_in` target `E68_Death1` 

Source `E67_Birth1` property `P4_has_time-span` target `E52_Time-Span1`

Source `E52_Time-Span1` property `P82_at_some_time_within` target `column "BirthDateLabel"`

Source `E68_Death1` property `P4_has_time-span` target `E52_Time-Span2`  

Source `E52_Time-Span2` property `P82_at_some_time_within` target `column "DeathDateLabel"`

Note: We add two columns to record the birth date and death date.

#### BirthDateLabel 
*PyTransform* 
```
if getValue("DateDescription").find("Birth")>=0:
    return getValue("DateBegSearch")+"/"+getValue("MonthBegSearch")+"/"+getValue("DayBegSearch")
```

#### DeathDateLabel 
*PyTransform* 
```
if getValue("DateDescription").find("Death")>=0:
    return getValue("DateBegSearch")
"
```

### further discussion
#### DateDescription
*Distinct Values*
```
Record last changed in Inquire
NULL
Active Date
Yes Internet Permission
Closing Date
Founding Date
Record entered in Inquire
NEA Award Year
Death Date
Birth Date
```

* Now we only use the Death Date and Birth Date. Do we need to add other Dates?

