Document references in Mongo DB are achieved using **@DbRef**
This is a way to link multiple documents.
Ideally, for better performance Embedded documents are more optimal than by document references.

As an example:
![SimpleWay_BankTransaction](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/BakTransaction_SimpleWay.png)

The problem with this approach is duplication of data which will lead to inconsistency issues which can be seen below

![DataInconsistencyBecauseOfDuplication](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/BankTransaction_ProblemWithDuplication.png)

Better solution is to for document references
![BetterSolution](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/BankTreansaction_BetterSolution.png)

## Relating Documents
![RelatingDocuments](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/RelatingDocuments.png)

![DBRefs](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/DBRef.png)

2nd Point --- MongoDB drivers doesn't support out of box we need to perform multiple queries.
But Spring MongoDB does it for us.

Also we need to remember in RelationDB world edits to one table will take care of edits to all the other tables if they are linked by Foreign Key concept.
But DBRefs are no way comparable to references defined in SQL databases.

![DB_Ref_Format](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/DBRef_Format.png)

Example
![DBFormat_Example](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/DBFormat_Example.png)

The order of these properties in DBRef has to be maintained.

Also DBRefs doesn't support cascades and they have to be programmed.



