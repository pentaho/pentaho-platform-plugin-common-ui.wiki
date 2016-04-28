# Table Of Contents

<!-- MarkdownTOC depth=0 autolink=true autoanchor=true bracket=round -->

- [Classifications of the Nature of Data](#classifications-of-the-nature-of-data)
  - [Stevens' **NOIR** classification](#stevens-noir-classification)
  - [Other](#other)
    - [Discrete vs Continuous](#discrete-vs-continuous)
    - [Length \(c.f. Bertin\)](#length-cf-bertin)
    - [Range \(c.f. Bertin\)](#range-cf-bertin)
- [Visual Properties](#visual-properties)
- [Visual Role Concept](#visual-role-concept)
  - [Visual Map](#visual-map)
- [Semantics of Visual Roles](#semantics-of-visual-roles)
  - [Nominal Visual Roles](#nominal-visual-roles)
    - [Multiple Data Properties](#multiple-data-properties)
  - [Ordinal Visual Roles](#ordinal-visual-roles)
  - [Quantitative Visual Roles](#quantitative-visual-roles)
- [How to make access to `attrs` easier](#how-to-make-access-to-attrs-easier)
- [Nested Visual Role Values and Bubbling](#nested-visual-role-values-and-bubbling)
- [`dataType` attribute and type unions](#datatype-attribute-and-type-unions)
- [Validation](#validation)
  - [Data type consistency](#data-type-consistency)
- [Support for Drag & Drop operations](#support-for-drag--drop-operations)
- [Editor Control That Edits a Visual Role](#editor-control-that-edits-a-visual-role)
- [Geographical role requirements of visual roles](#geographical-role-requirements-of-visual-roles)
- [Deep data property references](#deep-data-property-references)

<!-- /MarkdownTOC -->

<a name="classifications-of-the-nature-of-data"></a>
# Classifications of the Nature of Data

The nature of data is fundamental to the concept of _visual role_.

The following are existing classifications:

* Levels of Measurement / Scale of Measure — by [S. S. Stevens](https://en.wikipedia.org/wiki/Level_of_measurement) 
* Levels of Organization - by Jacques Bertin, in "Semiology of Graphics: Diagrams, Networks, Maps".

In all known classifications, there are two major classes:
Qualitative and Quantitative.

<a name="stevens-noir-classification"></a>
## Stevens' **NOIR** classification

* Qualitative
  * -> Individuals, Qualities, Categories, Classes, Names, Ordinals
  * **N**ominal
    * Visual perception characteristics (c.f. Berkin):
      * association, similarity, grouping — ≡
      * selection, differentiation, distinction — ≠
    * The visual representation does not communicate any universally accepted, 
      intrinsic order amongst the visual elements.
  * **O**rdinal
    * Visual perception characteristics (c.f. Berkin):
      * order — O
* Quantitative
  * -> Quantities
  * **I**nterval
    * numbers
    * date timestamp, a point in time
      * represented as a number of time units in relation to a reference date
    * May have units of measure (e.g. °C).
    * Visual perception characteristics
      * Can evaluate differences proportionally: 
        "The difference between these two points is three times the 
         difference between those other two points".
    * The difference between two _interval_ values is a _ratio_ value.
  * **R**atio
    * Numbers
    * "A ratio scale possesses a meaningful (unique and non-arbitrary) zero value."
    * Special cases
      * "Countinuous" ratios
        * Have units of measure
        * Are scalable (as in changing the unit of measurement)
      * "Counts"
        * _discrete_, unitless, not scalable ratios
        * some revised Stevens' classifications define
          an additional measurement level, "Absolute",
          that includes counts
    * Visual perception characteristics:
      * perception of proportion of a certain visual property 
        of two visual elements — Q
      * e.g. size, position with 0 

<a name="other"></a>
## Other

<a name="discrete-vs-continuous"></a>
### Discrete vs Continuous

* Qualitative
  * Is always _discrete_
  * Thus, in many contexts, _discrete_ is synonymous with _categorical_, _nominal_ or _ordinal_.      
* Quantitative
  * The mathematical concepts around the degree of "continuity" of numbers are "interesting"
      * see the topics [real line](https://en.wikipedia.org/wiki/Real_line), continuum, density
  * _discrete_:   integers, rationals, irrationals
  * _continuous_: reals
  * The degree of "continuity" of numbers doesn't seem to surface much in visual representation
    * At best, a relevant distinction exists between _integers_ and all other number types
    * All numbers use a linear scale for visual encoding.

<a name="length-cf-bertin"></a>
### Length (c.f. Bertin)

* The number of distinct values in a dataset/data property
* The number of distinct values that a visual representation can perceptibly communicate.
* Classes of
  * ?Normal? `[5, 15]`
  * Short (<= 4)
    * Binary (yes/no)
  * Long  (> 15)
* Applies directly to qualitative variables.
* Can also be applied to quantitative, continuous variables, 
  if these are divided into steps or classes,
  or to quantitative, discrete variables (like counts).
* While ratio variables have, by definition, infinite steps, for the purpose of **selective perception**,
  only a few steps are distinguishable.
  * For example, to use the _color value_ for selective perception purposes, at most 4 to 5 steps can be used.
  * So if the _color value_ is used to represent qualitative variables (or a discretization of a quantitative one), 
    it is only effective up to 4 or 5 distinct variable values.

<a name="range-cf-bertin"></a>
### Range (c.f. Bertin)

* The ratio between the highest and lowest value in the dataset / visual variable
* By definition, only applies to ratios...
* Related concept: the smallest perceptible difference (significance/precision)

<a name="visual-properties"></a>
# Visual Properties

Bertin identifies eight visual properties, organized into two main groups,
_Planar_ and _Retinal_:

* **Planar**
  * **Position** (Ratio)
    * **X** and **Y**
    * Rectangular or Polar coordinates
* **Retinal**
  * **Size** (Ratio)
    * area: &nbsp;
      <span style="font-size:10px">○</span>
      <span style="font-size:15px">○</span>
      <span style="font-size:25px">○</span>
    * line stroke width: &nbsp;
      <span style="font-size:10px">—</span>
      <span style="font-size:15px">—</span>
      <span style="font-size:25px">—</span>
    * length: &nbsp; |⟷|
  * **Orientation** (Ordinal)
    * of line: ── ╱ │ ╲ ──
  * **Color Hue** (Nominal)
    * <span style="color:red;font-weight:bold">red</span>,
      <span style="color:green;font-weight:bold">green</span>,
      <span style="color:blue;font-weight:bold">blue</span> 
  * **Color Value** (Ordinal)
    * brightness
  * **Texture** (Ordinal)
    * fill:   𝌆 𐄳 /// |||
    * stroke: 𝌀 ═ 𝌁 𝌅 -.-
  * **Shape** (Nominal)
    * ○ △ ☐ ☆ ♢

Each of the visual properties has an associated organization level that reflects its ability
to represent the different types of data levels of organization (or of measurement).

<a name="visual-role-concept"></a>
# Visual Role Concept

Visual roles are intimately related with visual properties.
Visual roles represent data by encoding it as visual properties of visual marks.
For example, 
a "color" visual role can use both the "color hue" and the "color value" visual properties
to control both the stroke color of line marks and the fill color of dot marks of a visualization.

Visual roles are exposed as part of the interface of a visualization, 
effectively decoupling it from concrete datasets.
The user can then map visual roles to compatible data properties of any dataset.

<a name="visual-map"></a>
## Visual Map

The **visual map** is a set of visual role mappings
that together configure a visualization for a specific dataset schema.

Essentially, a visual role mapping lists the names of the data properties that are mapped to it, or that _play_ it.

Some functionalities that we could expect a visual map to provide are better modeled by 
modifying or extending the data schema itself.
Examples include:

1. changing the data type or the measurement level of a data property
2. defining a calculated data property
3. defining the _natural order_ of a data property (which defaults to "dataset first occurrence order")

<a name="semantics-of-visual-roles"></a>
# Semantics of Visual Roles

Visual roles enable specifying a mapping between data and visual representation.

Useful visual encodings of data, for the purposes of analysis, are bijective functions:
there is a one-to-one correspondence between data values and visual representations.
It's an "encoding" and a "decoding".

Non-invertible visual encodings are *not* able to serve, simultaneously, 
the purposes of visual 
**representation** (from data to visual) and 
**identification** (from visual to data).
These can, however, serve the purposes of **artistic** representation of data.

<a name="nominal-visual-roles"></a>
## Nominal Visual Roles

A visual role is _nominal_ if it can (only) 
visually represent the difference between distinct values of data properties. 

When data properties play a _nominal_ visual role, 
there's more involved than a _namespace change_, from _data_ to _visual_ space.

Based on the bijective encoding concept explained above,
nominal visual roles together establish groups of analysis.
Nominal visual roles have a _group by_ semantics.
In "Visual SQL":

```sql
display "my/foo/viz" with
  "x" = group by family, product
```

Escaping the explicit _group by_ semantics is only possible if the data properties 
are known to be a **key** of the dataset being represented.

<a name="multiple-data-properties"></a>
### Multiple Data Properties

When multiple data properties play a nominal visual role, 
the one-to-one correspondence is from 
distinct data tuples to distinct visual elements.

The **order of data properties** in the association to a visual role does not 
change the bijective character of the correspondence, 
but may be reflected in other aspects of the visual representation.

Visualizations may represent _qualitative_ visual roles of multiple data properties in several ways:

1. By concatenating the textual values of data properties, in the specified order.
2. By displaying the hierarchical structure arising from an ordered, multi-level grouping.

<a name="ordinal-visual-roles"></a>
## Ordinal Visual Roles

A visual role is _ordinal_ if it can visually represent:

1. (nominal) the difference between distinct values of data properties, and also 
2. the order of the data values.

Ordinal visual roles can visually represent order. What _order_?

1. the direct or reversed _natural_ order of values:

   ```sql
   display "my/foo/viz" with
     "x" = group by family, product
           order by family.ordinal asc, product.ordinal desc
   ```
 
2. an explicit partial or total order of the values, given by a list of the values in the desired order:

   ```sql
   display "my/foo/viz" with
     "x" = group by family, product
           order by family.ordinal asc, order(product, ["good", "bad", "horrible"]) asc
   ```
 
3. the lexicographical order of the values' textual representation:

   ```sql
   display "my/foo/viz" with
     "x" = group by family, product
           order by family.label asc, product.label asc
   ```

4. the (natural) order of the value of **an aggregation over each group**:

   ```sql
   display "my/foo/viz" with
     "x" = group by family, product
           order by sum(sales), avg(quantity) desc
   ```

5. the number of rows in each group

   ```sql
   display "my/foo/viz" with
     "x" = group by family, product
           order by count(*)
   ```

6. the order defined by a custom comparer function

   ```sql
   display "my/foo/viz" with
     "x" = group by family, product
           order by function(groupa, groupb) {
             return this.base(groupa.sum("sales"), groupb.sum("sales"));
           }
   ```

Whenever an explicitly stated ordering is partial (returns 0 for two non-identical values), 
the natural ordering (a total order) is used as fallback to establish order.

<a name="quantitative-visual-roles"></a>
## Quantitative Visual Roles

A visual role is _quantitative_ if it can visually represent:

1. (nominal) the difference between distinct values of data properties, and also
2. the **natural** order of the data values
3. (interval) the **distance** between data values
4. (ratio) proportions, ratios of data values

Quantitative visual roles have a "select aggregate" semantics. In "Visual SQL":

```sql
 display "my/foo/viz" with
   "y" = select sum(sales), avg(quantity)
 ```

### Multiple Data Properties

A _quantitative_ visual role that accepts multiple data properties
will, in principle, "generate" a separate **data series** per data property.

The data properties can have equal or different _units_.
When different, these will, in principle, be encoded using different scales and axes.

The **order of data properties** in the association to a visual role may be the order of the generated series.

Visualizations may represent _quantitative_ visual roles of multiple data properties in several ways:

1. By displaying one axis per data property
   (as in [parallel coordinates](https://en.wikipedia.org/wiki/Parallel_coordinates) 
    or in [radar chart](https://en.wikipedia.org/wiki/Radar_chart)).
2. By displaying multiple series in a single axis

# Modal Visual Roles

Some visual roles which use _quantitative_ visual properties may know how to adapt themselves to 
display either quantitative or qualitative data properties.

When qualitative data is represented by a quantitative visual role, either:

1. the data is upcast, by arbitrarily enriching it with quantitative characteristics, or:
2. the visual representation adapts itself to the data, assuming a specialized, underutilized representation, 
   that does not require data upcasting and that more clearly conveys the real data organization level.

## "X axis" Visual Role Example
   
Take, for example, the "X axis" visual role.
It uses a _position_ visual property, which is _quantitative_, to represent the values of a data property. 

When the data property is also _quantitative_,  
the "X axis" visual role automatically works in _quantitative_ mode,
by using a linear scale to map the full, continuous range of data values to the available horizontal space.
 
When the data property is, instead, _qualitative_,
the "X axis" visual role automatically works in the specialized, underutilized, _qualitative_ mode.
The available horizontal space is split in as many equal parts as the number of distinct values of the data property.
Each such parts is assigned, orderly, to one of the data values.

The "X axis" visual role has no special mode for representing data values without a perceivable order.
We can thus say that the "X axis" visual role has specialized modes for the measurement levels: _ordinal_ and _quantitative_.

The distinction between _interval_ and _ratio_ can be addressed by whether the scale forces display of the value `0`.
In this sense, there could be separate _interval_ and _ratio_ modes.
However, it is not clear whether this distinction should be modeled as a _mode_ or as a scale option, exposed by the visualization.  

## Modeling as One Visual Role per Mode

We could model modal visual roles as multiple, separate visual roles.
The user would "drop" data properties in the desired one.

While this could be convenient for the purposes of metadata separation, 
it wouldn't be so much for the user.
The user most likely prefers an explicit modal experience,
through a single, "intelligent" visual role.

While we could also leave to the user interface the job of giving the sense of a single visual role, 
the model would still need to provide a way to know which visual roles were related and in what ways.
Overall, the modal visual roles seem to be a good bet.

## Downcasting Data to a Lower Level Visual Role

When a non-modal, _qualitative_ visual role is played by a _quantitative_ data property, 
the visual role cannot represent all of the richness (information) of the data property's values.

This is called a _downcast_ and is always valid.

In some cases, numbers are used for data that is just _nominal_ or _ordinal_.
Letters or other symbols could be used to the same effect.

In other cases, for purposes of analysis, it is desirable to ignore "higher" properties of numbers,
to enable focusing on the distinct values and their order (ignoring distance and proportion).

For a modal visual role, as described above,
its measurement level is automatically chosen to match the measurement level of the associated data properties.
Unfortunately, this strategy does not support the _downcast_ use case.
As such, the user should also be able to override the automatically determined mode of a modal visual role.

The user would be able to specify a visual role's measurement level as one of:
* `null` / auto — automatically chosen based on the measurement level of the associated data properties
* one of the measurement levels supported by the visual role

# Implementation — JavaScript Classes

## VisualRoleMapping

```js
/*
 * Sample values:
 * 
 * x: {
 *   level: "qualitative",
 *   attrs: [
 *     {name: "family"},
 *     {name: "product", isReverse: true},
 *   ]
 * }
 * 
 * y: {
 *   attrs: [
 *     {name: "sales", aggr: "sum"}
 *   ]
 * }
 *
 * y: {
 *   attrs: [
 *     {aggr: "count"}
 *   ]
 * }
 */
define(function() {
  
  return function(context) {
    
    var Complex = context.get("complex");
    
    return Complex.extend({
      // Computes the current level (of measurement), if possible, or returns `undefined`.
      // If the `level` property value is not `null`, return that value.
      // Otherwise return the auto value.
      get levelCurrent(),
      
      // Computes the auto value.
      // If `attrs` has no data properties:
      //  * return undefined
      // Otherwise:
      // TODO: needs review to incorporate nominal/ordinal distinction
      //  * return "qualitative" if there is at least one "qualitative" data property, or else
      //  * return "quantitative" (there is at least one "quantitative" data property)
      get levelAuto(),

      type: {
        id: "pentaho/visual/role",
        props: [
          {name: "level", type: "pentaho/visual/role/level"}  // TODO: discrete domain refinement
          {name: "attrs", type: ["pentaho/visual/role/attribute"]}
        ],
        
        // Possible measurement levels ("nominal", "ordinal", "quantitative").
        // null is converted to an array having both levels.
        // string[]
        _levels: null,
        
        get levels() {},
        set levels(value) {},
        
        // Computes possible levels (of measurement) of a modal visual role,
        // according to `type.levels` and `type.dataType`,
        // and caches the result.
        // Supports validation in not choosing an invalid automatic level of measurement.
        get levelsEffective() {},
        
        // Optional, allowed data type.
        // For all allowed measurement levels.
        // Defaults to "pentaho/type/value".
        // Accepts an UTypeReference.
        // string
        get dataType() {},
        set dataType(value) {}
        
        //length: +Infinity,
        //range:  +Infinity
      }
    });
  };
});
```

## VisualRoleMappingAttribute

Using the word _attribute_ in this context as synonymous with _data property_ so that the `attrs` property name
can be used with more propriety... (the name `props` would be equal to `Complex.Type#props` and become confusing).

The current level of the containing `VisualRoleMapping` determines whether the `aggregate` attribute is applicable.
When the measurement level is `"nominal"` or `"ordinal"`, `aggregate` does not apply (or would have to have a value like "group").
When it is `"quantitative"`, it applies.

No two `VisualRoleMappingAttribute` of a `VisualRoleMapping` can have the same `name` and `aggregate` combination. 

Overriding `key` to be composed of these two properties would not be a good idea, as updates to key properties are not
possible (or would be recognized as separate add and remove operations).
At least the `aggregate` property needs to be modifiable.
So it seems that in this case it is best to use the default `key`, based on the complex's `uid` and 
leave the unique `name` and `aggregate` constraint to be enforced by the `validate` method.

```js
define(function() {
  
  return function(context) {
    
    var Complex = context.get("complex");
    
    return Complex.extend({
      // How I wish...
      get uniqueConstraintKey() {
        return [this.getv("aggr"), this.getv("name")];
      },
      
      type: {
        id: "pentaho/visual/role/attribute",
        props: [
          {name: "name",      type: "string"},
          {name: "aggr",      type: "pentaho/visual/role/aggregation", value: "sum"}, // TODO: discrete domain refinement
          {name: "isReverse", type: "boolean", value: false}
        ]
      }
    });
  };
});
```

## Example usage

```js
define(["pentaho/visual/base"], function(modelFactory) {
  
  return function(context) {
    
    var VisualModel = context.get(modelFactory);
    
    return VisualModel.extend({
      type: {
        id: "my/foo/viz"
        props: [
          {
            name: "color",
            label: "Color",
            description: "The color visual role.",
            isOwned: true, // New Property attribute
            type: {
              base: "pentaho/visual/role/qualitative",
              props: {
                attrs: {countMin: 1}
              }
            }
          }
        ]
      }
    });
  };
});
```

<a name="how-to-make-access-to-attrs-easier"></a>
# How to make access to `attrs` easier

1. Being able to specify a custom base Property class that supports a direct `attrs` property?
2. Adding a `visualRoles` attribute to `VisualModel.Type` that would have a simplified syntax for configuring `props.attrs`.
   ```js
   define(["pentaho/visual/base"], function(modelFactory) {
      
      return function(context) {
        
        var VisualModel = context.get(modelFactory);
        
        return VisualModel.extend({
          type: {
            id: "my/foo/viz"
            visualRoles: [
              {
                name: "color",
                label: "Color",
                description: "The color visual role.",
                type: "qualitative", // default
                countMin: 1
              }
            ]
          }
        });
      };
    });
   ```

<a name="nested-visual-role-values-and-bubbling"></a>
# Nested Visual Role Values and Bubbling

A `VisualRoleMapping` contains a list of nested complexes, `VisualRoleMappingAttribute`.
Changes to its `attrs` property or to its elements will _not_ be visible to the visual model, 
unless **bubbling** is implemented.

The new `isOwned` attribute of `Property` will give complexes the ability to have other complex-valued properties behave like list properties do:

1. Values are automatically instantiated when the owner is constructed.
   Default `value` attribute configures the default instance.
2. Have a reference back to the owner complex (`Complex#setOwnership(owner, prop)`).
3. Calling `Complex#set(prop, value)` on the property, delegates to `Complex#configure(value)`.
4. Events kind of "bubble" to the owner complex.

Owned properties, however, only solve part of the problem.

<a name="datatype-attribute-and-type-unions"></a>
# `dataType` attribute and type unions

Type unions can increase the expressiveness of the _metadata model_.

For now, only a single type will be supported.
Modal visual roles need to specify `Element` and 
validate with a custom `validate` method.

<a name="validation"></a>
# Validation

1. If the `data` property is `null` consider "valid" (or emit no errors);
   just let the `data` property _required rule_ to fail the validation.
2. Otherwise:
   1. Every referenced data property, by name: 
      1. Must be defined in `data`
      2. Must be compatible with the visual role:
         1. Its type is a _subtype_ of the visual role's `dataType` attribute.
   2. The number of bound data properties must be valid, according to `countMin`, `countMax` 
      (already generically validated by complexes)
   3. Cannot have duplicate entries of property name and aggregation function
   4. Other custom validations
      1. E.g. geo roles

Either these validations are implemented on the "visual role value", 
and gain access to `data` through a reference to the containing complex,
or most of these validations can only be performed by the containing complex...

The above `isOwned` concept allows access to the owner complex's other properties.

<a name="data-type-consistency"></a>
## Data type consistency

For _qualitative_ visual roles that accept multiple data properties, 
disparate data types can easily be supported,
**as long as implementations always take the string value of data properties**.

For _quantitative_ visual roles that accept multiple data properties 
these each generally generate multiple, separate series, 
so multiple, different data types may make sense.

Any consistency rules must be implemented by visualizations using the `validate` method.

<a name="support-for-drag--drop-operations"></a>
# Support for Drag & Drop operations

As an initial approach some duplication of the validation code would be allowed.

1. Define `pentaho.visual.base.Model#isValidInsert(pListName, visualRoleMappingAttribute[, at])`
   1. Alternatively, consider defining the method directly at `pentaho.type.Complex#`.
2. Validate more or less the same:
  1. Referenced property is defined in `data`
  2. Compatible data type
  2. countMin, countMax
  3. Other custom validations (unit/crossed) ?

<a name="editor-control-that-edits-a-visual-role"></a>
# Editor Control That Edits a Visual Role

Implications of a nested type like the visual role.
It's a custom control anyway, so nesting is handled explicitly.

<a name="geographical-role-requirements-of-visual-roles"></a>
# Geographical role requirements of visual roles

We initially thought to use a generic metadata pairing scheme between a 
visual role and data properties to assert their compatibility.

Because this would be a kind of over-engineering for a single use case,
we've opted to see this case as a visual role subtype, 
where an additional `geoRole` type attribute can be supported.

The "geographical visual role" can, by default, 
simply assert that every data property has _some_ geographical role, no matter what.

Additional, possible behaviors include:
 
1. requiring one of a subset of allowed geographical roles
2. accepting only one data property of each type of geographical role
3. requiring contiguous geographical roles, in a geographical hierarchy
4. requiring correct ordering of data properties according to their geographical hierarchy

Further analysis of actual needs is necessary.

<a name="deep-data-property-references"></a>
# Deep data property references

In a future revision.