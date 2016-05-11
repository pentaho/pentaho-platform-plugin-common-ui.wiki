= VizAPI ~ View Lifecycle and Interface
Pentaho Millennium Falcon
// messes toc links... 
// see https://github.com/github/markup/issues/293
// and https://github.com/github/markup/issues/596
//:numbered:
:toc: manual
:toc-placement: preamble
:icons: // enable admonition icons

// When there is no preamble text, this is required to force toc creation...
toc::[]

A **Visualization** is constituted by a **Model** and a **View** class.
This document focuses on the lifecycle and interface of a visualization's _view_.

== View Construction

The view is given a model instance of a supported model type at construction time. 
This will be the view's model instance throughout its entire life. 
The given model may be in a valid or invalid state. 
A view does not immediately render/update itself at construction time.
An initial call to `update` is required.

== DOM Node(s)

=== How many DOM nodes does a view create per update?

A single DOM node was considered sufficient.

=== Can a view use a different root DOM node throughout its lifetime?

We didn't find a use case where this feature would be important.

We would support it solely in the name of flexibility.
Supporting it, however, would require a View to manage additional states, like _attached_ and _detached_.
So we chose simplicity, for now, and assumed that a view's DOM node cannot change.

=== Who creates the view's DOM node?

The best scenario is if a view creates its own DOM node:

. The view can decide on the best type of node (element or text), or element type.
. It makes it clear to both the application and the view that:
  .. it is the view that owns the DOM node
  .. it is the view that chooses the type of DOM node
  .. it is the view that sets the size of the DOM node
  .. (initial) render takes place in a _detached_ DOM node
     ... Generally, more performant
     ... Should not try to access the parent node
  .. there is no need to reset the DOM node when disposed (for reuse by others)
  .. there is no need to reset a given DOM node before rendering to it (because it was just created)

=== When is the DOM node created?

The first update creates the node.
The event `did:create` would signal the first successful update and would be 
the proper place for the application to hook the view's DOM node into
the main document:

```js
var view = new View(model);
  
view.on("did:create", function() {
  document.getElementById("container").appendChild(this.domNode);
});
```

== Reactive View

The view listens to changes in its model, reported by its "did:change" event.
This means that a view knows when it gets out of sync with its model 
(but not necessarily that it automatically updates when changes occur).

NOTE: The main form of communication with the view is through its model.

== Update Types and Invalidation

The first update of a view must be a full update.
However, finer grained updates are necessary for performance and usability reasons.

Three types of update operations were identified:

. Full-update
. Resize-update — the size (`width` or `height`) has changed
. Selection-update — the selection filter (`selectionFilter`) has changed

Each update type "cleans" a part or aspect of the view that was considered dirty (or invalid) — 
its **invalid bits**, respectively:

. `all`
. `size`
. `selection`

When a view is constructed, it has *all* bit invalid.

Specific visualization types may have advantage in supporting additional invalid bits and update types, 
so the bits set should be extensible.

== Change Batch and Invalid State — Deferred Updating

CAUTION: For now, we've opted to not schedule updates, 
and thus to processing them synchronously in the change events.
The deferred updates feature can be developed later, if needed.
Another related feature, **model transactions**, may also avoid the need for this altogether.

Multiple model changes could be made simultaneously in a single method call, 
like with a model "set" method that would accept an object of property names and values to set would allow. 

While this approach solves the most common cases, it cannot cope with batching of dissimilar operations 
like setting a value and removing an element from a list property. 

Another difficulty with the "group set" method approach is that it would still be necessary to 
have the model emit a single change event with all of the changed properties.

Another approach to this problem is to not update a view immediately when its model reports a change
but to **invalidate** itself, by setting the invalid bits affected by the observed changes.

If the changes cause the model itself to become invalid, the view cannot update itself. 
This, by itself, is sufficient to require that a view must be able to be out-of-sync with its model. 
It can only wait for subsequent model changes that make the model valid again.

If, however, the changes to the model don't make it invalid, then we cannot update immediately, 
because we want to be able to batch changes. 
If the view's auto-update option is false, then we just do nothing, 
and the view's update method needs to be explicitly called. 
Otherwise, the update call is deferred to a following browser event loop turn, 
by queuing up an update method call (if it hasn't been done so), using `setTimeout` or `setImmediate`.

When a view is invalid, it is not in sync with the current model values.
Processing any view interaction event at this time is, generally, not safe, 
cause the model can now be totally different from the one that generated the current DOM representation. 
Thus, views should not process interaction events if the view is in an invalid state.

Use cases:

. Changing width and height, results in a single render
. Grouping multiple changes improves performance

== Container Framework Lifecycle Integration

Providing an `isAutoUpdate` option would allow for better CDF and Angular integration, 
while still supporting the convenient, default auto-update behavior.

== Touching the Model

CAUTION: For now, we don't see a need for this, 
as we are being able to model everything we need to with 
the client metadata model and there's already have a kind of "event bubbling" in place.

Certain changes to the model may not be observable by it. 
This occurs when the contents of nested, native objects are changed. 
For these cases, and still be able to support fine-grained updates that normal property changes allow, 
it will be possible to **touch** a model property, resulting in a "will:change"/"did:change" event being emitted, 
as if the property's value had actually changed.
 
== Reasons for an `update` Method

. To be able to not immediately update a view at construction time
. To support the manual update scenario
. In auto mode and if deferred updates exist, 
   enables forcing an immediate update, and not having to wait for the scheduled one.

== Knowing When a View is Ready

Use cases:

. Receive back the created DOM node and append it to the DOM container
. Know when a snapshot picture can be taken (printing)
. Showing a spinning-wheel when busy

The best solution seems to be to support `{will,did,reject}:update` events:

```js
var view = new BarView(model);
  
view.on("will:update", function() {
  wheel.start();
});

view.on("did:update", function() {
  wheel.stop();
  
  // -> take snapshot picture
});

view.on("rejected:update", function() {
  wheel.stop();
});
```

== Size and Scrolling

The width and height properties given to a visualization represent the available container size 
in which a view can be displayed without any scrolling.
The view can render at any size it wants. 
It is the container's responsibility to decide what to do with underflow and overflow situations.

== Could multiple view instances share a model instance?

We didn't find a convincing use case for this.
However, we did find useful that two model instances could share a data table instance.

For sharing selection between two visualizations, 
we would link their models' selection filters, explicitly, through events.

== View State

=== Stored in the Model ?

A view would store its state as model properties. 
These could be provided only by advanced users (`Property.Type#isAdvanced = true`), 
or these could be always hidden (`Property.Type#isBrowsable = false`). 
This would have the advantage that view state would be serialized along with the model.

This solution has the implication that it would be hard for a model not 
to be dependent on a specific view type.

=== Stored beside the Model ?

The view controls its own internal state.
Uses the state model implementation it likes and needs only to be able to receive the initial state
and inform of its current state upon request, through a `getState()` method.

This gives the maximum freedom to the view class and keeps specific view state information off the main model.

The question that arises is how/where a view's state is stored, and what concepts emerge from that:

```js
{ // component ?
  
  model: {
    _: "my/ccc/bar",
    width:  100,
    height: 200,
    // ...
  },
  
  // The actual view used? Not a metadata-model instance, 
  // but a similar syntax could be used...
  view: {
    _:  "my/ccc/bar/View",
    model: "#1", // link to model?
    isAutoUpdate: true, // should we include these settings, to enable a full restoration of the original setup?
    state: { // JSON serializable state returned by `view.getState()`.
      // ...
    }
  }
}
```

== Disposal

To avoid memory leaks, a view must detach any event handlers from its DOM node(s) and 
null out its private DOM node property.

The DOM node's contents do not need to be cleared out, or its properties be reset to an initial state.

== Proposed View Interface

```js
var ViewInterface = {
  
  // Creates a new view instance, in an invalid state (does not update immediately).
  //
  // keyArgs: {
  //    // Optional initial state
  //    state: {},
  //    
  //    // Indicates if model changes automatically queue the view for update
  //    isAutoUpdate: boolean = true
  // }
  constructor: function(model, keyArgs) {
    
  },
  
  // Internal Regions bit map. Inherited.
  // Additional bits can be defined through
  // VisualBase.extends({
  //   bits: [ "layout", "footer" ] 
  // });
  _bits: {
    all: 1,
    size: 2,
    selection: 4,
    // custom user bits
    layout: 8,
    footer: 16
  },

  // >> Needs a public getter?
  _isAutoUpdate: boolean,

  // Gets the DOM node created by the view, or null, if not yet created.
  get domNode() : DOMNode;

  // Gets the model displayed by the view.
  get model() : !Model;
  
  // Gets a value that indicates if the view is in sync with the model.
  // >> Needs to be public?
  get _isValid() : boolean;

  // called by event "did:change";
  _didChange: function(ev) {
    
    this._invalidateChange(ev);
    
    if(this.isAutoUpdate) {
      this.update();
    }
  }
  
  _invalidateChange: function(ev) {
    // calls _invalidate(...) according to changed properties
  },
  
  // Marks the given view bit(s) as invalid
  _invalidate(viewBitId: string);
  
  // Marks the given view bit(s) as valid.
  // If no arguments, clears all dirty bits.
  _validate(viewBitId: string);
  
  // The invalid view bits (private)
  _invalidBits: number;
  
  // Gets a value that indicates if the view is currently being updated.
  get isUpdating() : boolean;

  // Starts the update of the view...
  // 1. Validates the model.
  // 2. Emits create and update events. Manages result Promise.
  // 3. Calls _updateDispatch
  // 4. Maintains isUpdating flag
  // >> What if already isUpdating ?? Force new update on end of current update?
  update() : !Promise<Result,Error>;
 
  // Dispatch to the appropriate view update method according to the current invalid bits.
  // Return Promise to signal async update.
  _updateDispatch();
  
  // Full update.
  // >> Must call _validate() or should the _updateDispatch method do it?
  // Return Promise to signal async update.
  _update() : Promise;
  
  // Specialized update methods
  // >> Must call _validate(.) ?
  _updateSize() : Promise;
  _updateSelection() : Promise;

  // Events
  event "did:create"; // occurs before first did:update
  
  event "will:update";
  event "did:update";
  event "rejected:update";
  
  // Event methods
  on(eventName : string, listener: function) : IDisposable;
  off(...);
  //once(...);
  
  // Returns a JSON serializable object.
  getState: function() {},
  
  // Disposes a view.
  dispose();
};
```

== Example -- Setting Up a View Instance

```js
// Main data was already fetched somehow.
var dataSpec = {/* ... */};
var data = new Table(dataSpec);

var modelSpec = {width: 100, height: 200, data: data};
var model = new Model(modelSpec);

model.type.defaultViewClass.then(function(BarView) {
  var view = new BarView(model);
  
  view.on("did:create", function() {
    document.getElementById("container").appendChild(this.domNode);
  });
  view.on("will:update", function() {
    wheel.start();
  });
  view.on("did:update", function() {
    wheel.stop();
  });
  view.on("rejected:update", function() {
    wheel.stop();
  });
  
  view.update();
});
```

If the view class to be used is already known, the following pure AMD code could be used instead: 
```js
var dataSpec = {/* ... */};
var data = new Table(dataSpec);

var modelSpec = {width: 100, height: 200, data: data};
var model = new Model(modelSpec);

require(["my/BarView"], function(BarView) {
  var view = new BarView(model);
  
  view.on("did:create", function() {
    document.getElementById("container").appendChild(this.domNode);
  });
  view.on("will:update", function() {
    wheel.start();
  });
  view.on("did:update", function() {
    wheel.stop();
  });
  view.on("rejected:update", function() {
    wheel.stop();
  });
  
  view.update();
});
```