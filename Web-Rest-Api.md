# Summary

# Communication



### Request

A typical request contains 2 parts of a message:
* ID of Api-Client (annotated as @PathVariable)
* Body (annotated as @RequestBody)

Communication without a @PathVariable are methods which not require an api client.

### Response

Any Response always sends a status code.

* 200 -> Technical seen everything is ok
* 400 ->
* 405 -> Wrong command used
* 415 -> Controller definition seems to be mismatching
    * This can be mismatching in consuming or producing parameters.

# Commands

### Post

A Post-Command describes a real action that has to be performed. This can be a connect to a gameserver or performing an attack.

### Get

A Get-Command is only used for reading objects or data. Its an equivalent for a property getter.

### Delete

A Delete-Command is used for removing, clearing or deleting something.

### Put

A Put-Command is only used in order to write objects or data. Its an equivalent for a property setter. 