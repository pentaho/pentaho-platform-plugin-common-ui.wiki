A Visualization is constituted by a Model and a View class.

## View Construction

The view is given a model instance of a supported model type at construction time. This will be the view's model instance throughout its entire life. The given model may be in a valid or invalid state. A view does not immediately render/update itself at construction time (see below).

## DOM Node(s)

### How many DOM nodes does a view create per update?

A single DOM node was considered sufficient.

### Can a view use a different root DOM node throughout its lifetime?

We didn't find a use case where this feature would be important. We would support it solely in the name of flexibility.
Supporting it, however, would require a View to manage additional states, like _attached_ and _detached_.
So we chose simplicity, for now, and assumed that a view's DOM node cannot change.

### Who creates the view's DOM node?

The best scenario is if a view creates its own DOM node:

1. The view can decide on the best type of node (element or text), or element type.
2. It makes it clear to both the application and the view that:
  1. it is the view that owns the DOM node
  2. it is the view that chooses the type of DOM node
  3. it is the view that sets the size of the DOM node
  4. (initial) render takes place in a _detached_ DOM node
     1. Generally, more performant
     2. Should not try to access the parent node
  5. there is no need to reset the DOM node when disposed (for reuse by others)
  6. there is no need to reset a given DOM node before rendering to it (because it was just created)

### When is the DOM node created?

The first update/render creates the node.

## Reactive View

The view listens to changes in its model, reported by its "did:change" event.
This means that a view knows when it gets out of sync with its model (but not necessarily that it automatically updates when changes occur).
The main form of communication with the view should be through its model.

## Update Types and Invalidation

Initially, a view must be fully rendered. However, finer grained rendering updates are necessary for performance and usability reasons.

Three types of update operations were identified:

1. Full-render (the initial render must be full).
2. Resize-render — the size (`width` or `height`) has changed.
3. Selection-render — the selection filter (`selectionFilter`) has changed.

Each update type "cleans" a part or aspect of the view that was considered dirty (or invalid) — its **invalid bits**, respectively:

1. all
2. size
3. selection

Specific visualization types may have advantage in supporting additional invalid bits and update types, so the bits set should be extensible.

## Change Batch and Invalid State — Deferred Updating

Multiple model changes could somehow be made simultaneously in a single method call, like a model set method that would accept an object of property names and values to set would allow. While this approach solves the most common cases, it cannot cope with batching of dissimilar operations like setting a value and removing an element from a list property. 
Another difficulty with the "group set" method approach is that it would still be necessary to have the model emit a single change event with all of the changed properties.

Another approach to this problem is to not update a view immediately, when its model reports a change.

The view only **invalidates** itself, by setting the invalid bits that correspond to the observed changes.

If the changes cause the model itself to become invalid, the view cannot update itself. This, by itself, is sufficient to require that a view must be able to be out-of-sync with its model. It can only wait for subsequent model changes that make the model valid again.

If, however, the changes to the model don't make it invalid, then we cannot update immediately, because we want to be able to batch changes. If the view's auto-update option is false, then we just do nothing, and the view's update method needs to be explicitly called. Otherwise, the update call is deferred to a following browser event loop turn, by queuing up an update method call (if it hasn't been done so), using setTimeout or setImmediate.

When a view is invalid, it is not in sync with the current model values. Processing any view interaction event at this time is, generally, not safe, cause the model can now be totally different from the one that generated the current DOM representation. Thus, views should not process interaction events if the view is in an invalid state.

Use cases:

1. Changing width and height, results in a single render
2. Grouping multiple changes improves performance

## Container Framework Lifecycle Integration

Providing an `autoUpdate` option would allow for better CDF and Angular integration, while still supporting the convenient, default auto-update behavior.

## Touching the Model

Certain changes to the model may not be observable by it. This occurs when the contents of nested, native objects are changed. For these cases, and still be able to support fine-grained updates that normal property changes allow, it will be possible to **touch** a model property, resulting in a "will:change"/"did:change" event being emitted, as if the property's value had actually changed

## Reasons for an Update Method

1. Supporting not immediately updating a view at construction time
2. Supporting a manual update mode
3. In auto mode, allows to force starting an update, instead of having to wait for the queued update

## Knowing When a View is Ready

Use cases:

1. Receive back the created DOM node and append it to the DOM container
2. Know when a snapshot picture can be taken (printing)
3. Showing a spinning-wheel when busy

Two solutions to address these cases were identified:
1. keyArgs.mount option — preferred for receiving back the DOM node? (see code below)
2. "{will,did,rejected}:update" events

## Size and Scrolling

The width and height properties given to a visualization represent the available container size in which a view can be displayed without any scrolling. The view can render at any size it wants. It is the container's responsibility to decide what to do with underflow and overflow situations.

## View State

A view stores state in model properties. Some of these properties could be provided only by an advanced user, or these could be always hidden (browsable:false). This has the advantage that state is serialized along with the model.

This has implications with multiple views sharing a model or a model knowing a specific view type.

Also, I wonder, if setting a state property should be listened to by the viz exactly in the same way as other properties intended for external control?

## Model Sharing

In principle, a model can be shared by multiple views. The model holds the data, in the “data” property and the selection filter, in the “selectionFilter” property. If a model is shared, then both the data and the selection are shared. A data table can also be shared by multiple models — the selection filter belongs to the model, not the data, so this also allows for the same data table to be used with different selections.

However, a problem seems to exist wrt to storing the state of the view in the model. If the model is shared by two views, these would receive each other’s changes to these special state model properties. If they are from the same view type… could these enter a loop?

## Disposal

To avoid memory leaks, a view must detach any event handlers from its DOM node(s) and null out its private DOM node property.

The DOM node's contents do not need to be cleared out, or its other properties reset to an initial state.

## View Interface

```js
var ViewInterface = {
  // Creates a new view instance, in an invalid state (does not update immediately).
  new: (modelOrModelSpec : Model | Object, 
            keyArgs: {
                // Indicates if model changes automatically queue the view for update
                autoUpdate: boolean = true, 
                
                // Called when the DOM node is created. Can also use the "did:update" event.
                mount: function(domNode)
           });
  
  _autoUpdate: boolean;
  _onMount:    function; // released when called the first time.

  // Gets the DOM node created by the view, or null, if not yet created.
  get domNode() : DOMNode;

  // Gets the model displayed by the view.
  get model() : !Model;
  
  // Gets a value that indicates if the view is in sync with the model.
  get isValid() : boolean;

  // Marks the given view bit(s) as invalid
  _invalidate(viewBit: todo);
  
  // The invalid view bits
  _invalidBits: todo;
  
  // Gets a value that indicates if the view is currently being updated.
  get isUpdating() : boolean;

  // Starts the update of the view...
  update() : !Promise<Result,Error>;
 
  // Dispatch to the appropriate view update method according to the current invalid bits.
  _update();
  
  // Full update
  _updateFull() : Promise;
  
  // Specialized update methods
  _updateSize() : Promise;
  _updateSelection() : Promise;

  // Update related events
  event "will:update";
  event "did:update";
  event "error:update";
  event "cancel:update";

  // Event methods
  on(eventName : string, listener: function) : IDisposable;
  off(...);
  once(...);
  
  // Disposes a view.
  dispose();
};
```

## Create a View Instance

**Preparation**

```js
// Main data was already fetched somehow.
var dataSpec = { /* ... */};
var data = new Table(dataSpec);

var modelSpec = {width: 100, height: 200, data: data};
var model = new Model(modelSpec);
```

**Method I**
```js
var view = new View(model, {
        mount: function(domNode) {
          document.getElementById("container").appendChild(domNode);
        }});

view.update();
```

**Method II**
```js
var view = new View(model);
view.once("did:update", function(ev) {
  document.getElementById("container").appendChild(this.domNode);
});
view.update();
```

## Open Questions

1. How a view detects that it is invalid because its model is being changed in suspended change events mode... (model version, listener queues?...)
2. If events were batched/aggregated at the model side, would this bring any benefit?
3. The current proposal cannot batch valid model changes for more than one event turn... (or model change events suspension is really needed?)
