#  Intro
I have performed CRM mapping reviews for:

- British Museum in 2012-2013:
  https://confluence.ontotext.com/display/ResearchSpace/BMX+Issues
  https://confluence.ontotext.com/display/ResearchSpace/BM+Association+Mapping+Problems 

- Yale Center for British Art in 2013: 
  https://confluence.ontotext.com/display/ResearchSpace/Yale+Mapping+Problems

I'd like to contribute this quick review of the SAAM LOD http://americanart.si.edu/collections/search/lod/about/. 
You've tried to follow the practice established by the BM, but I've noticed many problems.

I think that given the initiative http://americanartcollaborative.org/, now is a good moment to fix as many problems as possible, so the other museums learn from best practices.

mailto:Vladimir.Alexiev@ontotext.com, 2015-02-12

## Issues

- Maybe these should be entered as separate issues at the tracker https://github.com/usc-isi-i2/saam-lod/issues ?

- You don't have proper semantic resolution (content negotiation). Check all your resources with http://validator.linkeddata.org/vapour

- You got SAAM<->Wikipedia/DBepdia coreferencing, that's great.
One of the best coreferencing platforms is Wikidata, see http://vladimiralexiev.github.io/CH-names/README.html#sec-4 and https://twitter.com/hashtag/coreferencing.
I'll try to push SAAM person/institution into Wikidata. Does one of you have a Wikidata account so I can notify you?
  - Followup: such [property was created](https://www.wikidata.org/wiki/Wikidata:Property_proposal/Archive/29#P1795) on Wikidata in Mar 2015: [P1795](https://www.wikidata.org/wiki/Property:P1795). It was loaded to Mix-n-Match immediately and coreferencing began. As of Mar 2017, [4485 persons are coreferenced](https://tools.wmflabs.org/mix-n-match/#/catalog/39) (53%) and there are 3% auto-matches to be verified.

## Ontology

- http://edan.si.edu/saam/id/ontologies/PE_has_note_artistbio
Has no data. At least it should say domain, range, subprop of, definedBy
Same for all your ontology terms. 

- http://edan.si.edu/saam/id/ontologies/
Has no data. At least it should say ontology, who, when

- The ontology needs to be published just like the data.
Better yet, publish it with a tool like LODE, Neologism or Parrot (see http://vocab.getty.edu/ontology for an example of the latter)

- http://edan.si.edu/saam/id/ontologies/PE_property,
http://edan.si.edu/saam/id/ontologies/EE_Association
You're using the pattern I created for BM, so why not just use the BM Ontology?
Why make classes and properties that are isomorphic to it but not the same?
The best approach would be to standardize "CRM Extensions" that are useful for museums.
http://americanartcollaborative.org/ is a great venue for that, but please also talk to BM.

## Persons
- http://edan.si.edu/saam/id/person-institution/2297
P69_is_associated_with is applicable to E29 Design or Procedure, not Person

- http://edan.si.edu/saam/id/person-institution/6898
That corresponds to http://americanart.si.edu/collections/search/artist/?id=6898,
but the data doesn't match: LOD has no name, and it's a Group not a Person

- http://edan.si.edu/saam/id/thesauri/place/Cape-Cod_none_Massachusetts_United-States
Has no data except Type. Please add label and parent place. 
(Better yet, use a GeoNames URL if possible)

- http://edan.si.edu/saam/id/thesauri/nationality/American
E74_Group and E55_Type are disjoint, so don't declare it both.
On the other hand, E74_Group and skos:Concept are not mutually exclusive (though CRM SIG scorns upon using Concepts for such things)

## Associations

- http://edan.si.edu/saam/id/object/2004.33.4R-V/production/association/Artist
You got P140 and P141 reversed.

- Furthermore, the whole association is not needed in this case IMHO. P14_carried_out_by says who did it, and P2_has_type = Artist doesn't add much. If the type is important, you can put it on Production since there's only one actor (eg could call it "Artistic Production", or if you have more specific info then "Painting" would be better)

## Objects

- http://edan.si.edu/saam/id/object/2004.33.4R-V
The object has too little data. Don't you have info about dimensions, some images, inscriptions?
LATER: ok, I see more data in http://edan.si.edu/saam/id/object/1979.98.143.
This print has inscriptions, please emit them if you have them in the database.

- http://edan.si.edu/saam/id/object/1980.71
PE_medium_description "oil on canvas": if possible, emit this in structured form.
Material is "consists of" and technique is "used general technique".
If you don't have the two separated, use just the latter.

- http://edan.si.edu/saam/id/object/74510/production
This resource has no info except the following (pretty useless)
  - produced the same object as http://edan.si.edu/saam/id/object/2004.33.4R-V/production (strange)
  - http://edan.si.edu/saam/id/object/74510/production/date with all fields being "n.d."

- http://edan.si.edu/saam/id/object/14286/production/date
  - You've put "1934, published 1936" in 4 fields, but please put it in only rdfs:label. P79,80 are supposed to carry qualifiers like "circa", and P82 is supposed to carry a date not string. 
  The best is to parse the label and extract these:
```
  P82a_begin_of_the_begin "1934"^^xsd:gYear;
  P82b_end_of_the_end "1936"^^xsd:gYear;
```
- You don't need a parasitic http://edan.si.edu/saam/id/object/14286/production just to carry the date.
  Just put the date node at http://edan.si.edu/saam/id/object/1979.98.143/production/date.
  BM couldn't do this because they have no correlation of production facts in their database. Eg given two production activities on the same objet and two dates, they don't know which date pertains to which activity

- http://edan.si.edu/saam/id/object/2004.33.4R-V/acquisition
  - If it's E8_Acquisition, it better have some "transfer acquisition" fields (P22,23,24), not only "transfer custody" fields.
  - It says transferred from "Fred D. Bentley, Sr" in free text. Don't you have that in structured form to emit as P23 & P28?

## Other

- http://edan.si.edu/saam/id/thesauri/role
Hmm, why doesn't this list the values as "is skos:inScheme of"?
Other resources display inverse properties like "is ... of", but not this one.

- http://edan.si.edu/saam/id/the-smithsonian-american-art-museum
Has no info except type
