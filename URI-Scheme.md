The URIs for all entities will have a common prefix

```
id.americanart.si.edu
```

The prefix for each type of data will be defined as follows:

* Objects
```
/object/{ObjectID}
```

* Constituents
```
/constituent/{ConsituentID}
```
In previous discussions we considered the idea of defining the URIs for constituents as `/person/{ConsituentID}`. This creates the problem of distinguishing people and organizations in all tables that have constituents; in some of these tables we don't have the data to know which is which and it makes the mapping much harder.