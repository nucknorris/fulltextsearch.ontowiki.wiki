# UseCases 

### creating an index  for single resourceClass
* via Frontend (GUI) (__done__)
* via REST-Interface (__toDo__) --> show http request

### update of existing resources in an index
* reindex resource after update of properties (__done__)
* reindex resource after deletion of properties (__done__)
* reindex resource after insertion of new properties (__done__)

### create new entry in index for new instantiated class-resource 
* index of new resources via lookup of existing class - instances (__toDo__)

### delete existing resources from index by resourceUri
* delete entry in index after deletion in model (__done__)

### reindex all known resources  (__toDo__)
__versioning: old data remains the same while new data is index (old entries will be overwritten)__
* after bulk import 
* after import of dumps
* after rollback