One of the major design goals of Trig is to make Actions easy to test.  Primarily, this entails the wrapping of Context variables as well as the activation and deactivation of Actions at will during testing.

### Trig.Context
Trig's Context class tries to make it easy to 'fake' a transaction so that for simple tests that don't involve queries, for example, you don't have to actually insert all your test records, and you can simply call the action the way Trig normally would, without DML actually having been done.

Context has all of the Trigger contextual variables, though some of them are renamed due to the limitations of Apex, and unfortunately, due to Apex's lack of generics, the Lists and Maps are of generic SObjects, not typecasted to the specific SObjectType that would normally be the case in the Trigger variables.  The downside is that you'll need to typecast your SObjects in your Actions.

#### Member Variables

* `List<SObject> newList` - Equivalent to Trigger.new
* `List<SObject> oldList` - Equivalent to Trigger.old
* `Map<Id, SObject> newMap` - Trigger.newMap
* `Map<Id, SObject> oldMap`
* `TriggerOperation operation` - Trigger.operationType (valid in v44.0+)
* `Integer size`
* `Boolean isInsert`
* `Boolean isUpdate`
* `Boolean isDelete`
* `Boolean isUndelete`
* `Boolean isBefore`
* `Boolean isAfter`
* `Boolean hasIds` - True if the records in the current Context should have Ids on them (which is all of them but TriggerOperation.BEFORE_INSERT)
* `Boolean hasOld` - True if `Trigger.old` and `Trigger.oldMap` would be available in the current context (inserts, updates)
* `Boolean hasNew` - True if the context is not a Delete trigger
* `SObjectType objectType` - Context tries to inspect the SObjects to determine the SObjectType of the records represented by the Context.

#### Factory methods
The constructor for Context isn't available to client code - instead, factory methods are meant to be used, in order to make creating Contexts easier in test methods, and retain consistency.

* `Context.beforeInsert(List<SObject> newList)`
* `Context.beforeInsert(SObject newSObject)`
* `Context.afterInsert(Map<Id, SObject> newMap)`
* `Context.afterInsert(newSObject)`
* `Context.beforeUpdate(Map<Id, SObject> oldMap, Map<Id, SObject> newMap)`
* `Context.beforeUpdate(SObject oldSObject, SObject newSObject)`
* `Context.afterUpdate(Map<Id, SObject> oldMap, Map<Id, SObject> newMap)`
* `Context.afterUpdate(SObject oldSObject, SObject newSObject)`
* `Context.beforeDelete(Map<Id, SObject> oldMap)`
* `Context.beforeDelete(SObject oldSObject)`
* `Context.afterDelete(Map<Id, SObject> oldMap)`
* `Context.afterDelete(SObject oldSObject)`
* `Context.afterUndelete(Map<Id, SObject> newMap)`
* `Context.afterUndelete(SObject newSObject)`

### Trig.Activation
This class sets parameters so that you can activate or deactivate Actions and Handlers at will.  By default, this only works in Tests and results in a `Trig.Activation.CannotDeactivateException` if you try to deactivate anything outside of test code, but there is a custom metadata type where you can allow this to happen outside of tests.