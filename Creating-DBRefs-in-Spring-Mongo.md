Example of Embedded document
![EmbeddedDocument](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/Example_EmbeddedDocument.png)

Now it’s an embedded document for Engine as we didn’t specify any annotations.
If we want references then we have to make following changes

![DocumentReferences](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/Example_DocumentReference.png)

Spring Data fetches documents that are referenced with @DbRef automatically.
However, there is a hitch -- Cascading doesn't work out of the box
![InsertFails_CascadingNotSupported](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/Insert_Doesn'tWork.png)

Inner Objects have to be saved first and then the main objects have to be saved so that each of the objected gets updates in Mongo.
![CorrectWay_To_Insert_Document](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/CorrectWay_ToInsert.png)

### Lazy Loading
![Lazy Loading](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/LazyLoads.png)

## DbRefs
![DBRef Functionality](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/DBRefsFunctionality.png)

### Embedded Documents would be fetch 
![Embedded Documents Fetch](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/EmbeddedDocuments_Fetch.png)

### Fetch via DbRefs will not
![FetchViaDbRefs](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/DbRefDpocument_WontBe_Fetched.png)





