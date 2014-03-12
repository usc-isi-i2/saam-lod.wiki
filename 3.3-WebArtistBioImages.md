This thesaurus could be more easily defined by defining a view that selects the distinct `MediaView`s.
We will do this in a future version of Karma that supports SQL queries so that we don't required views in the Smithsonian database.

### Sample Data

```
ConstituentID,FileName,	MediaView,PrimaryDisplay,PublicCaption,	ObjectNumber,ObjectID
52,"portrait_image_113717.jpg","Luce",0,"National Portrait Gallery, Smithsonian Institution",null,null
52,"1966.64.1_1a.jpg","Permanent Collection",1,"Ivan Albright, <i>Self Portrait  55 East Division Street</i>, 1948, lithograph on paper, Smithsonian American Art Museum,Museum purchase 1966.64.1.","1966.64.1",219
```

ConstituentID | FileName | MediaView | PrimaryDisplay | PublicCaption | ObjectNumber | ObjectID | 
--- | --- | --- | --- | --- | --- | --- |
52 | portrait_image_113717.jpg" | Luce | 0 | National Portrait Gallery, Smithsonian Institution | null | null
52 | 1966.64.1_1a.jpg | Permanent Collection | 1 | Ivan Albright, <i>Self Portrait  55 East Division Street</i>, 1948, lithograph on paper, Smithsonian American Art Museum,Museum purchase 1966.64.1. | 1966.64.1 | 219 |

Here we are defining the thesaurus of media types, in the  `MediaView` column.

See [[WebArtistBioImages]]
___

### Semantic Types

#### MediaView_URI
*PyTransform* defined in [[WebArtistBioImages]]

Here we are defining the thesaurus, so we define the class to be `skos:Concept`

*Mapping* `classLink` of `skos:Concept`

#### Scheme_URI
Every concept is in the same scheme `thesauri/mediaview`. 

*AddColumn* with value `thesauri/mediaview`

Here we are defining the thesaurus, so we define the class to be `skos:Concept`

*Mapping* `classLink` of `skos:Concept`

#### MediaView
This column contains the preferred label for our concepts. 

*Mapping* `skos:prefLabel` of `skos:Concept`

### Object Properties

Source `skos:Concept1` property  `skos:inScheme`  target `skos:ConceptScheme1`