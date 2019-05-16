With the way Trig is written, there are a few things you need to know to get started, but once you are familiar with them, it should be pretty easy to keep moving quickly.

## Writing your first trigger
As an example, we are going to copy the Account name into a custom field in all of its Contacts every time the name changes.

#### First, let's look at `Account.trigger`:
```
trigger Account on Account(before insert, after insert, before update, after update, before delete, after delete, after undelete) {
    Trig.Dispatcher.run(new AccountHandler());
}
```
There are a few things to unpack here:
* We have a Dispatcher class, on which we are calling `run()`
* We have AccountHandler(), which we haven't created yet.
The first point is important to note: We don't call object handlers directly, we _dispatch_ them through Trig, so that Trig can figure out if the hander is active, if it should be called, which method should be called on it - all that is done inside Trig.
Because of the second point, we can't save this yet, but leave it open for once we create the AccountHandler.

#### Next, we'll create `AccountHandler.cls`:
```java
public without sharing class AccountHandler extends Trig.Handler {

    // This is required by Trig.Handler for organizing handlers properly.
    public SObjectType handledSObjectType() {
        return Account.SObjectType;
    }
}
```
Notice that:
* We have to extend the class `Trig.Handler`.
* We have to implement one method called `handledSObjectType()` and return the SObjectType that the handler is handling.  This makes it easier for Trig to disambiguate between handlers when more than one are called in a transaction.
* The handler doesn't do anything yet.  This so far is just the bare minimum that we need in order to successfully save the class.  Go ahead and do so, and you can also now save the Account.trigger as well.

#### Create the Action
Now that we've gotten most of the plumbing out of the way, let's get to the heart of the matter.  We need to update some Contacts.  Let's create `AccountNameContactUpdateAction.cls`:
```java
public without sharing class AccountNameContactUpdateAction implements Trig.Action {

    // Required by Trig.Action.  Sets some meta-info about this Action so that it can be organized
    // and called as intended by Trig.
    public Trig.ActionBehavior getBehavior() {
        return new Trig.ActionBehavior(this, 'Account.AccountNameContactUpdateAction').setById();
    }

    // Finally! This is where the action happens - where we update Contacts as required.
    public Trig.RunResult run(Trig.Context context, Trig.PrefetchedData data) {
        Set<Id> accountIdsThatChangedNames = getAccountIdsThatChangedNames(context.newList, context.oldMap);
        if (accountIdsThatChangedNames.isEmpty()) {
            // If we didn't process any accounts, we can return null or a new
            // Trig.RunResult; this means that if something updates Accounts
            // again, we are liable to see those IDs again in this method.
            return null;
        }
        List<Contact> queriedContacts = [
            SELECT Id, AccountId, Account_Name__c
            FROM Contact
            WHERE AccountId IN :accountIdsThatChangedNames
        ];
        List<Contact> contactsForUpdate = new List<Contact> ();
        for (Contact cont : queriedContacts) {
            Account contactsAccount = (Account)context.newMap.get(cont.AccountId);
            if (cont.Account_Name__c != contactsAccount.Name) {
                cont.Account_Name__c = contactsAccount.Name;
                contactsForUpdate.add(cont);
            }
        }
        update contactsForUpdate;

        // This ensures that now that we've processed at least these accounts,
        // we won't see these accounts again in this transaction, even if the
        // Account trigger is triggered again (by Workflow, for example).
        return new Trig.RunResult(accountIdsThatChangedNames);
    }

    /**
     * Gets Ids of accounts where the Name field changed
     *
     * @param newList The new list of Accounts (as SObjects)
     * @param oldMap The old map of Accounts (as SObjects)
     *
     * @return The Set of Ids that represents the accounts that changed
     */
    private Set<Id> getAccountIdsThatChangedNames(List<SObject> newList, Map<Id, SObject> oldMap) {
        Set<Id> accountIdsThatChangedNames = new Set<Id> ();
        for (SObject sobj : newList) {
            Account newAccount = (Account)sobj;
            Account oldAccount = (Account)oldMap.get(newAccount.Id);
            if (newAccount.Name != oldAccount.Name) {
                accountIdsThatChangedNames.add(newAccount.Id);
            }
        }
        return accountIdsThatChangedNames;
    }
}
```

**NOW** we have a lot to unpack!
* We have a `getBehavior()` method.
  * This method sets some properties about the Action and sets any Anti-Recursion strategies we want to use.
  * The `ActionBehavior` constructor wants a reference to the Action it represents (`this`), and a string.  The string should be what is considered the unique name for this action.  You'll use this to deactivate the action in testing, and Trig uses it to differentiate this action from other actions.  It's helpful to have a naming scheme here that is easy to remember so you don't have to look it up all the time, but is also pretty much guaranteed to be unique in your org.
  * We're using ById anti-recursion for this example, which ensures that if you return a set of Ids in the run method, you won't see those same Ids again in the same transaction for this Action.  There's also CallLimit, by setting `.setCallLimit(limit)` so that the run method will run at most `limit` times in the transaction, no matter what Ids are called.  You can combine the two by just chaining calls, like `new Trig.ActionBehavior(...).setById().setCallLimit(1);`.  More on ActionBehavior in the ActionBehavior documentation.
* We have a `run()` method.
  * This is where our actual business logic goes.  `run()` takes 2 arguments: context and data.
    * `context` is a wrapper around the `Trigger` variables (`Trigger.new`, `Trigger.old`, etc).  You should use the Context data instead of looking to Trigger data directly, as it enables us to make tests more easily.
    * `data` is a simple object that just holds a key-value map (`Map<String, Object>`) of data that was set in the handler using the `Handler.prefetch(Context)` method (which is optional and we didn't create it in our handler thus far).  More on prefetching later; you can safely ignore it for now.
  * `run()` returns a `Trig.RunResult` object.  This is so that Trig can get feedback on how your run method ran, primarily for anti-recursion techniques.  Are we using the CallLimit anti-recursion technique? If so, should we count this against the call limit? If so, `return new Trig.RunResult(true);`.  If not, `return new Trig.RunResult(false)`.  Did use `ById` in our ActionBehavior, and thus we don't want to see certain Ids again for this transaction? then `return new Trig.RunResult(setOfIds)`.  If no records were processed, or you're not using any anti-recursion technique, or you're in a Before Insert context where you don't have Ids to send - just return `null` (or the boolean constructor) and Trig will handle it accordingly.

#### But wait, there's more
There's one more thing we're missing: Our Action isn't being called by anything yet! We need to reference it in our `AccountHandler` so that it is called on `after update`.

`AccountHandler.cls`:
```java
public without sharing class AccountHandler extends Trig.Handler {

    // This is required by Trig.Handler for organizing handlers properly.
    public SObjectType handledSObjectType() {
        return Account.SObjectType;
    }

    public override List<Trig.Action> afterUpdate() {
        return new List<Trig.Action> {
            new AccountNameContactUpdateAction()
        };
    }
}
```
We just created our `afterUpdate()` method!
* Note that it's an `override`.  The `Trig.Handler` class inside Trig provides default implementations for these methods so that you don't have to write them all (like in the very infrequently used `afterUndelete()` case - it would be annoying to have to write those in boilerplate code every time)
* The `afterUpdate()` method doesn't execute anything - it only instantiates a list of Actions to be returned to Trig for it to figure out when to call them.

#### Moving on
So there you have it - your first trigger using Trig.  The great thing is, now that you have an Account trigger and handler, you don't need to write one again.  Your next project can simply just be a new Action, and adding that action to the AccountHandler's most appropriate list.

There are many more functionalities of Trig, however, that allow you to reduce resource consumption, temporarily deactivate Actions and Handlers, 'fake' a transaction for testing, and more.  See the other Wiki pages for more info!