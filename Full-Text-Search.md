We will see how to implement a full text search for an application that uses MongoDB.
Text Indexes are bits and pieces which make full text search a possibility.

![TextIndexes](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/TextIndexes.png)

![Annotations](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/FullTestSearch_Annotations.png)

Note: Both title and aboutMe fields are Text indexed and both are of equal weight.

### Full Text Search Example with equal weights

![FullTextSearch Example](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/FullTextSearch_Example.png)

The output are two possibilities here based on the order of the documents.
Dan is picked because he has Java in the title.
John is picked because Java is there in about me.

Notice that Java Guru is not selected as name property is not indexed.

![How Indexing Works](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/FullTextSearch_Weights_HowItWorks.png)

![WeightedIndexes](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/FullTextSearch_Weighting.png)

![Weighted Indexes Code Snippet](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/WeightedIndexesExample.png)

### Executing Full Text Search
![ExecutingFullTextSearch](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/ExecutingFullTextSearch.png)

Code is available @
https://github.com/vddmgithub/MongoDBSpringBoot/tree/master/src

