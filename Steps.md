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

## When

### a {entityname} named {alias} is created with the following values
This steps creates a new record of the specified entityname. After creating it, it will get the specified alias.

{entityname}: This is the logicalname of the entity you are looking for.  
{alias}: Alias of this record, so it can be referenced in future steps. See [Aliases](Writing-Features#aliases).

### an {entityname} named {alias} is created with the following values
Same as step above. Added for grammar purposes.

## Then