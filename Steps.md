# General Steps

## Given

### an existing {entityname} named {alias} with the following values
This steps finds an existing record. If it exists, then it will get the specified alias. If it's not found, an error is thrown.

{entityname}: This is the logicalname of the entity you are looking for.  
{alias}: Alias of this record, so it can be referenced in future steps. See [Aliases](Writing-Features#aliases).

### a {entityname} named {alias} with the following values
This steps creates a new record of the specified entityname. After creating it, it will get the specified alias.

{entityname}: This is the logicalname of the entity you are looking for.  
{alias}: Alias of this record, so it can be referenced in future steps. See [Aliases](Writing-Features#aliases).

### an {entityname} named {alias} with the following values
Same as step above. Added for grammar purposes.

### {alias} has the process stage {stageName}
A record with a specified alias will be moved to a specific stage in the business process flow. The record must be in a state where the specified stage is in the current active path of the business process flow.

{alias}: Alias of a record that was specified before this step.  
{stageName}: Name of the stage that the record must be moved to in its business process flow.

## When

### a {entityname} named {alias} is created with the following values
This steps creates a new record of the specified entityname. After creating it, it will get the specified alias.

{entityname}: This is the logicalname of the entity you are looking for.  
{alias}: Alias of this record, so it can be referenced in future steps. See [Aliases](Writing-Features#aliases).

### an {entityname} named {alias} is created with the following values
Same as step above. Added for grammar purposes.

### the process stage of {alias} is changed to {stageName}
A record with a specified alias will be moved to a specific stage in the business process flow. The record must be in a state where the specified stage is in the current active path of the business process flow.

{alias}: Alias of a record that was specified before this step.  
{stageName}: Name of the stage that the record must be moved to in its business process flow.

### {alias} is moved to the next process stage
A record with a specified alias will be moved to the next stage in its business process flow.

{alias}: Alias of a record that was specified before this step.  

### {alias} is updated with the following values
A record with a specified alias will be updated with the values specified in the table

{alias}: Alias of a record that was specified before this step.  

### all asynchronous processes for {alias} are finished
This step will wait until all system jobs are finished that are related to a specified alias. It will timeout in 30 seconds. It will not wait for for system jobs that are child jobs if they are regarding a different record. In example if the alias is a contact, it will wait until the contact's system jobs are all finished. If the system jobs triggers a asynchronous workflow for its parent account, it will not wait for that.

## Then