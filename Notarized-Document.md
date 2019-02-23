### Component Framework
The following UML class diagram shows a high-level view of the abstract component types.
![Bali Component Framework](https://raw.githubusercontent.com/craterdog-bali/js-bali-component-framework/master/docs/images/ComponentFramework.png)

The abstract types are _Italicized_ with a yellow background and the supporting utility types have a green background.

### Abstract Components
This framework uses several of the more common [Gang of Four Design Patterns](https://en.wikipedia.org/wiki/Design_Patterns) including the [Composite](https://en.wikipedia.org/wiki/Composite_pattern), [Iterator](https://en.wikipedia.org/wiki/Iterator_pattern) and [Visitor](https://en.wikipedia.org/wiki/Visitor_pattern) patterns to implement the abstract components.
The [`bali.Component`](https://github.com/craterdog-bali/js-bali-component-framework/blob/master/src/abstractions/Component.js) abstract type provides the foundation for all other types in the Bali Component Framework™. It defines canonical implementations for common methods that all component types provide including:
 * **`getType()`** - Returns a reference to the Bali type definition for the component. The reference is a URL that can be used to retrieve the document containing the type definition from the Bali Nebula™.
 * **`toString()`** - Returns a canonically formatted source string containing the Bali Document Notation™ form of this component.
 * **`isEqualTo(that)`** - Returns whether or not this component is equal to that component when compared using the standard [`bali.Comparator`](https://github.com/craterdog-bali/js-bali-component-framework/blob/master/src/utilities/Comparator.js) utility type.
 * **`comparedTo(that)`** - Returns a _signum_ value showing how this component compares to that component again using the standard [`bali.Comparator`](https://github.com/craterdog-bali/js-bali-component-framework/blob/master/src/utilities/Comparator.js) utility type: `-1` if this < that; `0` if this = that; and `1` if this > that.
 * **`isMatchedBy(pattern)`** - Returns whether or not the specified pattern matches this component. The pattern may be a [regular expression](https://en.wikipedia.org/wiki/Regular_expression) that is used to match the source string for this component, or another component that is used as a template to see if this component matches it.

The abstract components are split into two types of components:
 * [`bali.Element`](https://github.com/craterdog-bali/js-bali-component-framework/blob/master/src/abstractions/Element.js) - Elemental components that are atomic in nature and not generally broken down into smaller parts.
 * [`bali.Composite`](https://github.com/craterdog-bali/js-bali-component-framework/blob/master/src/abstractions/Composite.js) - Composite components that are made up of smaller subcomponents including elements and other composite components.
 
Complex nested component structures may be constructed out of composite components. The [`bali.Visitor`](https://github.com/craterdog-bali/js-bali-component-framework/blob/master/src/utilities/Visitor.js) component is designed to visit each subcomponent in a complex component and perform tasks based on the type of visited component. For example, any component can be visited by a [`bali.Formatter`](https://github.com/craterdog-bali/js-bali-component-framework/blob/master/src/utilities/Formatter.js) visitor which generates the corresponding Bali Document Notation™ source string for the component.

### Component Details
The following UML class diagram shows the details for the base component types.
![Bali Component Details](https://raw.githubusercontent.com/craterdog-bali/js-bali-component-framework/master/docs/images/ComponentDetails.png)

Notice that in addition to the canonical methods defined by the [`bali.Component`](https://github.com/craterdog-bali/js-bali-component-framework/blob/master/src/abstractions/Component.js) abstract type a component may be parameterized to further constrain its type and behavior. In the [example transaction document](Home#example-document) the numbers representing currency amounts where parameterized with the currency type (`$USD` or `$EUR`). Also the timestamp was parameterized with the location information `($city: "Madrid", $country: "Spain")` which can be used to determine the timezone for the timestamp.

