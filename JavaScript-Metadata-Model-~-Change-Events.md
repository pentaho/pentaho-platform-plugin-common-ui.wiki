# Change Events

Changes in model objects are modeled as `actions` — **change actions** —
and expose _will_, _did_ and _rejected_ events.

Note that, in general, _change actions_ are not **data actions**,
as the latter are actions performed _on_ a subset of data, identified by a _data filter_,
and whose effects can even be external to the data object itself (e.g. _execute_).
In contrast, _change actions_ are actions that _mutate_ a model object in some way.

## Transactional changes

* A model object may be in transactional change mode

* Cancellability of a set of changes, as a whole, via the `will:change` event

* Non-observability of intermediate, possibly inconsistent, states

* Notification of changes _per change set_, not _per change/operation_

* Worflow

  1. Assume a complex object:
    ```js
    var model = new MyModel({foo: 0, bar: 0});
    ```
  1. Transactional mode is entered:
    ```js
    var changeset = model.beginChanges();
    ```
  1. The changeset knows its owner:
    ```js
    expect(changeset.owner).toBe(model);
    ```
  1. Several _mutable_ operations are perfomed _on the model_,
     and are translated into one or more `Change` objects,
     that are stored in the model's _current changeset_.
     For example, assuming `model` is a `Complex` value:
     ```js
     model.set("foo", 1);
     model.set("bar", 2);
     model.set("bar", 3);
     ```
  1. Ideally, operation arguments that
     need to be converted and can result in errors,
     should performed immediately, and
     `Change` objects should store the already converted arguments.

  1. Any read operation performed on the model will see the still unmutated model:
     ```js
     expect(model.get("foo")).toBe(0);
     ```
  1. The changeset can be explicitly canceled, by calling:
     ```js
     changeset.cancel();
     ```
     It would not be the model object's current changeset anymore.

  1. The changeset can be committed:
     ```js
     var actionResult = changeset.commit();
     ```
     The commit algorithm goes like this:
     1. emit the `will:change` event
        1. listeners can cancel the event
        1. listeners can modify the changeset to be applied,
            by adding new `Change` objects to changeset or
            by modifying or removing existing `Change` objects.
        1. `Change` objects expose methods that allow listeners to modify them,
            and should perform argument validations immediately,
            so that any errors are thrown in the context of the listener
            that is modifying a change object.
     1. lock the `Change` objects in the changeset.
     1. if the event was canceled _or_ the changeset is empty,
        emit a `rejected:change` event and
        return an _action canceled_ result.
     1. otherwise, _do_ the action:
        1. apply each of the `Change`s in the changeset
        1. ideally this does not fail, but if it does,
           emit a `rejected:change` event
           and return an _action failed_ result
           (and leave the model in a possibly inconsistent state).
     1. emit the `did:change` event and
        return an _action fulfilled_ result.

### Questions

* Why is this not _really_ a transaction?

  A transaction would imply that we could _rollback_ to the
  initial state, in case of a failure, midway in the _do_ step.

  While this would not be an impossible feat,
  it's quite more complicated to achieve.
  We'd need _undo_ operations on the changes.
  For example,
  for "change property value" operations, we'd need to store the previous values,
  and for undoing a "sort" operation, we'd need to store a snapshot
  of the previous element positions.

  But do these types of actions ever fail?
  While for change property value operations this is true,
  (because converting the new values to the
   _value type_ of the _property type_ while creating changes,
  makes possible errors surface early on)
  for list operations this is false,
  as these can be invalid and are harder to antecipate
  (maintain a simulated list? a simulated count?).

* What should happen if `model.beginChanges()` is called
  when a _current_ changeset already exists?
  1. the _current_ changeset is returned;
     should it then be required that the changeset's methods
     `cancel`/`commit` be called twice?
  1. a new, nested changeset is returned;
     what should be the return value of `changeset.commit()`?
     A `Promise`?
* Does _transaction mode_ affect contained, nested objects?
  * It would begin/cancel/commit transaction mode in every contained object,
     recursively to any level?

## Ambient transactions

Instead of each object managing its own local transaction,
transactions could be _contextual_.

> Is there a current, ambient transaction?
> Does the `ambientTransaction` variable, that would live in some module
  we control, have a value?

In this approach,
any model object that is mutated while a transaction is current,
registers an associated changeset in the current transaction.

The model object does **not** store the changeset within it —
it does not have a current changeset, but instead an associated changeset in
the ambient transaction.

```js
var Complex = Element.extend({
  // ...
  set: function(prop, value) {
    // Always use a Change.
    var scope = new TransactionScope();
    try {
      var change = this._getPropertiesChangeIn(scope.transaction);

      // Register the set property change
      change.set(prop, value);

      // Say we're done here.
      scope.complete();
    } finally {
      // If the txn is local, then this will commit it.
      // Otherwise, whoever "owns" the txn will, eventually.
      scope.dispose();
    }
  },

  _getPropertiesChangeIn: function(txn) {
    var enlistement = this._enlistIn(txn);
    var changeset = enlistment.changeset;

    var change = changeset.length ? changeset[0]: null;
    if(!change)
      changeset.push((change = new PropertiesChange()));

    return change;
  },

  _enlistIn: function(txn) {
    var enlistment = txn.getEnlistement(this.uid);
    if(!enlistement) {
      // Use an appropriate Enlistement object or class.
      var changeset = Changeset.to([]);
      enlistement = {
        changeset: changeset,

        // standard enlistment interface:
        uid:      this.uid,
        will:     this._changeWill.bind(this, changeset),
        "do":     this._changeDo.bind(this, changeset),
        did:      this._changeDid.bind(this, changeset),
        rejected: this._changeRejected.bind(this, changeset)
      };
      txn.enlist(enlistement);
    }

    return enlistement;
  },

  _changeWill: function(changeset) {
    // If !changeset.length return new UserError("noop");
    // Emit will event.
    var ev = new WillChangeEvent(this, changeset);
    if(!this._emitSafe(ev)) {
      // If event canceled return reason (or create one).
      return ev.canceledReason || new UserError("canceled");
    }

    // If !changeset.length return new UserError("noop");
  },

  _changeDo: function(changeset) {
    var me = this;
    changeset.lock();
    changeset.forEach(function(change) {
      change.propertyNames.forEach(function(name) {
        var value = change.get(name);
        me._values[name] = value;
      });
    });
  },

  _changeDid: function(changeset) {
    // Emit did:change event.
    var ev = new DidChangeEvent(this, changeset);
    this._emitSafe(ev);
  },

  _changeRejected: function(changeset, reason) {

    changeset.lock();

    // Emit did:change event.
    var ev = new RejectedChangeEvent(this, changeset, reason);
    this._emitSafe(ev);
  }
});

var ambientTransaction = null;

// This whole design is based on .Net's
// System.Transaction and System.TransactionScope
var TransactionScope = Base.extend({
  constructor: function(txn) {
    // Did I create the transaction?
    // Did I replace the current transaction?

    var previousTxn = Transaction.current;
    var ownTxn = false;
    if(!txn && !(txn = previousTxn)) {
      ownTxn = true;
      txn = Transaction.current = new Transaction();
    }

    this._isComplete = false;
    O.setConst(this, "_previousTxn", previousTxn);
    O.setConst(this, "_ownTxn", ownTxn);
    O.setConst(this, "transaction", txn);
  },

  // Marks the work within the scope complete.
  complete: function() {
    this._isComplete = true;
  },

  dispose: function() {
    // Restore previous ambient transaction, if any, if different.
    Transaction.current = this._previousTxn;

    if(!this._isComplete) {
      // Something went wrong, as work within the scope was
      // not marked complete...
      this.transaction.rollback();
    } else if(this._ownTxn) {
      this.transaction.commit();
    }
    // else, whoever owns the transaction should commit it.
  }
});

var Transaction = Base.extend({
  constructor: function() {
    this._enlistmentsByParticipantUid = {};
  },

  // Gets an enlistement for the given participant id.
  getEnlistement: function(participantUid) {},

  // Disposes the transaction.
  dispose: function() {
    // not sure there's ever anything to do here,
    // but to, possibly, remove it from being the ambient transaction?
    if(ambientTransaction === this)
      ambientTransaction = null;
  }
}, {
  // Gets the ambient transaction
  get current() {
    return ambientTransaction;
  },

  set current(_) {
    ambientTransaction = _ || null;
  }
});

var Change = Base.extend({

});

```

## Bubbling events

What was presented related to transactions allows changes on multiple
objects to be part of an ambient transaction.
These objects may even not reference each other.

Another goal is to be able to be notified that some nested object changed,
or for change events that occur in contained objects bubble somehow to the containers.

DOM does this easily, because every node has a single parent node,
and bubbling, thus, only has the parent direction to go.
For a general object graph like that of our model,
there is no default bubbling direction.

If an object is contained by multiple container objects,
all of the containers would be interesting bubble targets.

Bubbling can be simulated by using normal events.
A container could register listeners for the contained objects' events
it is interested in.
This requires either explicit per event type registrations,
or the use of some form of event wild-card registration.

This places the decision of being a route for bubbling,
and for which event types, on each object type.
Depending on the implementation, this may also require the storage of
event registration handles.

In the DOM, however, to bubble or not to bubble is a characteristic of the event type,
and every node can receive bubbled events of any type, from any contained node.

One difference in the simulated form of bubbling is that the order of listeners along
the hierarchy depends on the position of the container listener in the
contained event registrations store.

Another thing that is harder to implement in the simulated form is avoiding cycles
in the case of cyclic containment.

To have a true bubbling model, we'd need to have some notion of bubbling parent(s).

```js
var EventSource = Class.extend({

  bubblingTargets: [
    // {instance: object, part: "name"}, // part is a property or an index
  ]
});
```

Events would be bubbled up and would have a way to know the _path_ back to the
`source` of the event:

```js
var Event = Class.extend({
  sourcePath: [],
  //source: object
});
```

As the event is bubbled, the current bubbling target's `instance` is the `this` of
that target's listeners and its `part` property is prepended to the event's `sourcePath`.

Apparently, this integrates transparently with transactions.
This only augments the listeners of an object with all the listeners on bubbling paths.

Just like with the DOM, the emission algorithm would benefit (in stability) from
getting an immutable listeners list at the beginning of the process.
It could be something like:

```js
[
  {
    target:    {instance: Object, part: "name"}, // <-- a bubblingTarget object from above
    listeners: [ /* ... */ ]
  },

  // ...
]
```