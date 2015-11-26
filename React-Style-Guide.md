# React Style Guide & Best Practices
## Table of Contents

1. Basic Rules
1. Components
	1. React.Component vs React.createClass
	1. Props & State
	1. Mixins
	1. Naming
	1. Declaration
	1. Alignment
	1. Tags
	1. Quotes
	1. Comment
	1. Methods
	1. Component Organisation
1. Flux
1. Testing
1. Credits
1. Inspired by


## Basic Rules

 - Only include one React component per file.
 - Always use JSX syntax.
 - Remember [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single_res
 ponsibility_principle).
 - Do not use ```React.createElement``` unless you're initializing the app from a file that is not JSX.
 - Always set ```propTypes``` for validation and self-documentation.
 - Always set ```key=``` for child DOM elements.
 - Avoid ```state``
> *Why?* When building a stateful component, think about the minimal possible representation of its state, and only store those properties in this.state.


## Components

### React.Component vs React.createClass

 - Use **class extends React.Component** unless you have a very good reason to use mixins.

> *Why?* React component class syntax will follow the syntax of your whole code. Also, you can’t be surprised by ```React.createClass``` behaviour like autobinding or different named methods. It is also a bit less verbose syntax than the ```React.createClass``` one.

### Props & State

 - Don't pass props to state. 

> *Why?* Using props, passed down from parent, to generate state in ```getInitialState()``` often leads to duplication of "source of truth", i.e. where the real data is. [Read More](https://facebook.github.io/react/tips/props-in-getInitialState-as-anti-pattern.html)

```javascript
	// BAD
	var MessageBox = React.createClass({
		getInitialState: function() {
			return {nameWithQualifier: 'Mr. ' + this.props.name};
		},

		render: function() {
			return <div>{this.state.nameWithQualifier}</div>;
		}
	});

	React.render(<MessageBox name="Rogers"/>, mountNode);

	// GOOD
	var MessageBox = React.createClass({
	render: function() {
			return <div>{'Mr. ' + this.props.name}</div>;
		}
	});

	React.render(<MessageBox name="Rogers"/>, mountNode);
```

 - Always use camelCase for prop names.

```javascript
	// BAD
	<Foo
	  UserName="hello"
	  phone_number={12345678}
	/>

	// GOOD
	<Foo
	  userName="hello"
	  phoneNumber={12345678}
	/>
```

### Mixins

 - Don't use mixins.

> *Why?* Mixins will get [deprecated](https://medium.com/@dan_abramov/mixins-are-dead-long-live-higher-order-components-94a0d2f9e750)

### Naming

 - Use ```.jsx``` extension for React components.
 - Use PascalCase for React components and filenames (e.g., ```ListItem.jsx```). 
 - Use the filename as the component name. E.g., ```ListItem.jsx``` reference ```ListItem```

### Declaration
 - Do not use displayName for naming components. Instead, name the component by reference.

```javascript
	// BAD
	export default React.createClass({
		displayName: 'ListItem',
		// [..]
	});

	// GOOD
	export default class ListItem extends React.Component {
		// [..]
	}

```

### Alignment

 - Each prop on a new line

```javascript
	// BAD
	<Foo firstParam="bar" secondParam="bar2" />

	// GOOD
	<Foo
		firstParam="bar"
		secondParam="bar2"
	/>

	// GOOD for one prop
	<Foo param="bar" />
```

### Tags

 - Always self-close tags that have no children.

```javascript
	// BAD
	<Foo className="someClass"></Foo>

	// GOOD
	<Foo className="someClass" />
```

### Quotes

 - Always use double quotes for JSX attributes and single quotes for all other JS.

> *Why?* JSX attributes [can't contain escaped quotes](http://eslint.org/docs/rules/jsx-quotes), so double quotes make conjunctions like "don't" easier to type. Regular HTML attributes also typically use double quotes instead of single, so JSX attributes mirror this convention.

```javascript
	// BAD
	<Foo param='bar' />

	// GOOD
	<Foo param="bar" />

	// BAD
	<Foo style={{ margin: "1px" }} />

	// GOOD
	<Foo style={{ margin: '1px' }} />
```

### Comments

 - Write a comment at the top of the component class if the component belongs to a parent component, especially if the parent component is passing in props.

```javascript
	// BAD
	export default class Card extends React.Component {}

	// GOOD
	/**
	 * @parent root
	 * @props {Array} items
	 */
	export default class Card extends React.Component {}
```

### Methods

 - Class instance methods should do one thing. (Single Responsibility Principle)
 - Don't change state in a child component without letting the parent component know. 

> *Why?* Deeply nested components are really hard and can be confusing at times if you use too much state and instead of using props data.


 - Use less state and more ```this.props``` in your render method.

> *Why?* Read [Props vs State](https://github.com/uberVU/react-guide/blob/master/props-vs-state.md) by uberVU


 - Don't forget to ```.bind()``` your events methods.

> *Why?* Because you're most likely going to be using a scoped this in a function inside of a function.

 - Always map over child DOM elements and create child components instead.

```javascript
  // GOOD
  render: function() {
	var people = this.props.people.map(function (person) {
	  if (person){
		return (
		  <Person
			person = {person}
			handleUpdate = {this.handleUpdate}
			key = {person.id}/>
		);
	  }
	}, this);

	return (
	  <ul>
		{people}
	  </ul>
	)
  }

  // BETTER
  render: function() {

	return (
	  <ul>
		{
		  this.props.people.map(function (person) {
			if (person){
			  return (
				<Person
				  person = {person}
				  handleUpdate = {this.handleUpdate}
				  key = {person.id}/>
			  );
			}
		  }, this);
		}
	  </ul>
	)
  }
```


### Component organisation

#### ES6
	
 - Every component need to have a constructor.

 - You can refactor away your ```getInitialState()``` method by moving its return value to be assigned to the ```this.state``` instance variable in your class constructor.
 
 - React's `createClass` functionality was that it automatically bound your methods to a component instance. With the move to ES6 classes, we must handle this binding ourselves. The React team recommends prebinding in the constructor.


```javascript
	import React, {Component, PropTypes} from 'react';

	const PropTypes = {
	   text: PropTypes.string
	};

	const defaultProps = {
	   text: 'Hello World'
	};

	export default class Element extends React.Component {

		constructor () {
			super();
			this.state = {
				someState: initialValue
			}
			this._bind('handleClick');
		}

		handleClick () {
			// do something
		}
	   
	   	render () {
		  	return (
			 	<p onClick={this.handleClick}>{this.props.text}</p>\

		  	);
	   	}

	   	_bind(...methods) {
		  	methods.forEach( (method) => this[method] = this[method].bind(this) );
	   }

	}

	Element.propTypes = propTypes;
	Element.defaultProps = defaultProps;
```

```javascript
var React = require('react');
React.createClass({

   mixins : [],
   propTypes: {},
   getInitialState: function() {},
   getDefaultProps: function() {},

   componentWillMount: function() {},
   componentWillReceiveProps: function() {},
   componentWillUnmount: function() {},

   someHelperMethod: function() {},
   someOtherInstanceMethod: function() {},
   dynamicCss: function() {},

   render : function() {},

   _addPoints: function() {}

})
```

## Inspired by

 1. [Best Practices for building large React applications](http://blog.siftscience.com/blog/2015/best-practices-for-building-large-react-applications)
 2. [Refactoring React components to ES6 Classes](http://www.newmediacampaigns.com/blog/refactoring-react-components-to-es6-classes)
 3. [What React component class syntax should I use?](http://reactkungfu.com/2015/07/what-react-component-class-syntax-should-i-use/)
 4. [An opinionated guide to React.js best practices and conventions](https://web-design-weekly.com/2015/01/29/opinionated-guide-react-js-best-practices-conventions/)
 5. [Airbnb React/JSX Style Guide by airbnb](https://github.com/airbnb/javascript/blob/master/react/README.md)
 6. [React Style Guide by coderjonny](https://github.com/coderjonny/react-style-guide/blob/master/README.md)