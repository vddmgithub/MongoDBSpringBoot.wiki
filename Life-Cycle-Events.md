![LifeCycleEventsDefinition](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/LifeCycleEvents_Def.png)
![LifeCycleEvents_Before](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/LifeCycleEvents_Before.png)
![LifeCycleEvents_After](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/LifeCycleEvents_After.png)
![LifeCycleEventsSaveOrUpdate](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/LifeCycleEvents_SaveOrUpdate.png)
![Load](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/LifeCycleEvents_Load.png)
![Deletes ](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/LifeCycleEvents_Delete.png)
![EventBehavior](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/LifeCycleEvents_EventBehavior.png)

## Implementation Snippets
![AbstractEventListener](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/AbstractMongoEventListener.png)
![BeforeSaveListener](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/BeforeSaveListener.png)

Don’t put all listener events into one global listener class it looses Single Responsibility Principle and there by code becomes non maintainable.

Best way is each feature should have its listeners registered in one class.