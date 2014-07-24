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

# Doku 
* API description 
* JavaDoc
* Installation guide 
	* elaticsearch 
		* specific config (elasticsearch.yml)
	* rdfindexer 
		* update properties
		* build war --> tip for deployment
		* execute
	
## !!!???!!! Metadata
* add graphUri to entry to get the origin of the resource (knowledge base) 
* index of resource for single graphs(objectType)  and index resource merged (all graphs / indexName==objectType) --> count of written resources is count of all requested __ graphs + 1 __