## Topics covered 
1. Insert One
2. Insert Many
3. Delete
4. UpdateMany
5. Custom Converters

### Initial Set Up
First delete al documents and then seed the documents meaning add documents
![DeleteAndSeed](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/DeleteAndInsertSeed.png)

### Inserting Individually
![Individual Insertion](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/InsertIndividually.png)

### Inserting in bulk
This would be better performant than individual inserts
![Bulk Inserts](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/bulkInserts.png)

### Delete
![Delete ](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/deletes.png)

### UpdateMany
![UpdatesMultiple](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/updates.png)

## Custom Coverters
We have data types both in Java world and mongoDB then why conversions?
The reason could be we want data in one form to another form.

This can be achieved through custom coverters..

### Read Converter
![ReadConverters](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/readConverters.png)

### Write Converter
![Write Converters](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/writeConverter.png)

### Registering Converters
![Registration Of Converteres](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/registeringConverters.png)

**Note: ** Any class which has @Configuration, @SprinBootApplication its methods can be annotated with @Bean

### Effect of Conversion

**Before Conversion**
Notice aircraft field

![Before Conversion](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/beforeConversion.png)

![After conversion](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/afterConversion.png)

### Code
https://github.com/vddmgithub/MongoDBSpringBoot/tree/master/src