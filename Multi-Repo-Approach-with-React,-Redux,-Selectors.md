*A full implementation of all the concepts in this article can be found on github: [todo-app](https://github.com/thinkloop/todo-app), [todo-redux-state](https://github.com/thinkloop/todo-redux-state), [todo-react-components](https://github.com/thinkloop/todo-react-components)*

***

### Views vs. Data
UIs can be seen as having two distinct parts: 
- **views:** components, html elements, layout, style, etc.
- **data:** text, labels, event handlers, class names, properties, etc.

Data populates views and allows them to be interactive, while views render visual elements on screen, and define the range of possible interactivity. Example of data and view:

```javascript
// data
const data = {
  buttonLabel: 'Add Todo',
  buttonAction: () => console.log('clicked button action')
};

// view
<button onclick={ data.buttonAction }>{ data.buttonLabel }</button>
```

It is very beneficial for views and data to remain as decoupled and separate as possible. This allows for:

- easier modification and reuse of views
- easier modification and reuse of data
- lower maximum complexity of code
- separation of concerns
- separation of skills

Which lead to the most important goals of code design:
- fast iterability
- easy maintainability

### Coupling is the Devil
The problem is, it can be difficult to identify, and consistently adhere to, the right division of responsibilities - especially given the way apps are structured. The current state-of-the-art is to have a monolithic ui project broken into folders that demarcate concerns (i.e. actions, components, etc.). The right code should go in the right folders, but the app runs with few repercussions either way (other than the gradual buildup of debilitating technical debt). Deciding on abstractions becomes a delicate skill-driven task of subtleties with little support or guidance. Eventually logic leaks between concerns, the lines muddy, the cycle repeats, and a refactor is required. I would argue that managing coupling is the single most difficult and important responsibility of a lead engineer or architect.

What if the process surrounding decoupling was more deliberate, and involved, than simply choosing where to paste code? What if the border between concerns was wide and glaring, clearly demarcating responsibilities? What if there was built-in architectural resiliency against coupling? 

### Multi Repo Approach
Multi repo projects are projects whose various logical components are physically separated into their own complete, runnable, stand-alone projects in their own repos. Each project exports a structured interface that can be imported and implemented by any other project. They are materially separate, as well as architecturally separate and work-flow separate. They have no knowledge of each other, and can be iterated and versioned independently of each other, by different teams, with differing skill-sets. The process of putting together a final app, becomes a process of integrating defined apis - a process of deliberately and judiciously introducing coupling to specific and isolated parts of an app.

### 3-Repo UIs (React, Redux, Selectors)
UIs are especially well-suited for a multi-repo approach. Their differing concerns also differ wildly in terms of logistics. Consider the contrasting requirements between view and state when it comes to:

- testing methodology (unit vs ui)
- project dependencies (display libs vs data libs)
- required skill-sets (html-css vs js)
- build and deploy processes
- folder structures

It makes sense to use multiple repos, even without considering the architectural decoupling. The rise of structured micro-frameworks like [react](https://facebook.github.io/react/) and [redux](https://github.com/reactjs/redux) make it easy. 

I recommend building uis in 3-repos:

1. **view**: react components
2. **state**: redux state container
3. **integration**: selectors

See a complete example of a 3-repo todo app on github: 

- [Todo App Repo](https://github.com/thinkloop/todo-app) (integration selectors)
  - [View Repo](https://github.com/thinkloop/todo-react-components) (react components)
  - [State Repo](https://github.com/thinkloop/todo-redux-state) (redux state)

### Repo 1 of 3: View (React Components)
React, and other component-based view frameworks, enable the development of encapsulated data-driven ui elements that can be composed into a single, exportable top-level component. They make it easy to share an entire view contained within a repo. This is how the todo view repo [exports its interface](https://github.com/thinkloop/todo-react-components/blob/master/src/todo-react-components.js):

```javascript
import component from './component';
import * as TODO_STATUSES from './todos/constants/statuses';

// export api for other apps to use
export default {
	component,

	constants: {
		TODO_STATUSES
	}
};
```

And here is how the [todo app](https://github.com/thinkloop/todo-app) imports it:

```javascript
// import view
import { component, constants } from 'todo-react-components'; 

// render entire ui with empty data
component(htmlElement, {});

// dump available constants
console.log(constants);
```

The main `component` object is a top-level component that renders the entire ui to the dom using react. Code for it could look like this:

```javascript
import React from 'react';
import { render } from 'react-dom';

import TodosPage from './todos/todos-page';

export default function (htmlElement, data) {
	let page = <TodosPage
			className="todos-page"
			{ ...data.todos }
			siteHeader={ data.siteHeader }
		/>;

	// render to dom using react
	render(page, htmlElement);
}
```

Notice that it accepts an html element, and a `data` object as input. The `data` object is a generic object that contains all the data the view needs. Here is an example of `data` for the todo app:

```json
{  
  "selectedPage":"HOME",
  "url":"/",
  "siteHeader":{  
    "labelHome":"Todo App",
    "labelAbout":"About",
    "hrefHome":"/",
    "hrefAbout":"/about",
    "selectedPage":"HOME"
  },
  "todos":{  
    "newForm":{  
      "placeholder":"What do you need to do?"
    },
    "list":[  
      {  
        "description":"Buy tomatoes from grocery store",
        "dateCreated":"2016-09-19T18:44:15.635",
        "isComplete":false,
        "id":"10",
        "buttonLabel":"delete"
      },
      {  
        "description":"Finish writing blog post",
        "dateCreated":"2016-09-20T18:44:18.635",
        "isComplete":false,
        "id":"3",
        "buttonLabel":"delete"
      }
    ],
    "summary":{  
      "countIncomplete":"2 pending",
      "countComplete":"0 complete",
      "countTotal":"2 total",
      "selectedSummaryStatus":"TOTAL"
    }
  }
}
```

If `data` changes and `component` is re-invoked, the ui will re-render showing the updated display.

There are no backend services, or state containers or ajax requests or business logic in the view repo - only a hierarchy of react components responding to passed in data. The view is built selfishly in isolation with the sole goal of modeling itself in the simplest possible way. This helps ensure that:

- component interfaces remain minimal
- component logic is limited to display concerns
- components are generalized and reusable for multiple purposes
- components can be developed with a smaller display-specific skill set
- components can have their own tests, dependencies and project structure

Some tips to maintain clean interfaces:

- de-structure objects into individual props as you descend down the hierarchy tree
- group inner component interfaces into higher-level objects as you climb up the hierarchy tree
- child components should have no knowledge of parent components
- prefer nested, hierarchical, denormalized data
- prefer arrays over objects
- pass in all strings, labels, and text for more flexible component re-use
- name things with as little specificity as possible, but no less
- name things relative to ui elements not domain knowledge: "onClickButton" instead of "onClickAddTodo"
- prefer props over state
- only use local state for: forms, performance, temporary data, or special circumstances

### Repo 2 of 3: State (Redux State Container)
Redux is a state container. It is unrelated to views, or react, and can be used for many purposes. It manages the transformation of data based on defined actions. The key insight of redux is that it groups all changes of a particular part of state in the same place, regardless of what originating actions triggered them. This makes it easy to reason about changes over time. Like views, state does well being decoupled from other parts of the app. This helps ensure that:

- state remains minimal
- state remains flat, flexible and easily transformable into different shapes for varying uses
- state can be developed with a smaller skill set, independent of views
- state can be versioned and iterated independently of views
- state can have its own tests, dependencies and project structure

The state repo exports a simple interface that includes the following properties:

- `state`: a snapshot of current state
- `actions`: a list of all runnable actions that transform state
- `subscribe`: a function to listen to changes in state

An application can import and implement the state repo like this:

```
//import the state project
import { state, actions, subscribe } from 'todo-redux-state';

// listen to state changes and log them to console
subscribe(() => console.log(state));

// perform an action: load todos
actions.todos.loadTodos();

// perform an action: add todo
actions.todos.addTodo('demo test 1');

// perform an action: remove todo
actions.todos.removeTodo('3');
```

As each action completes, the `subscribe` callback is invoked logging the latest state to console.

The state container has no views or ui. It must be developed programmatically using tests and other console-based tools. This allows it to be focused on its primary function of producing flexible and minimal state that can fulfill the needs of potentially many implementations. Guidelines:

- state should be flat, shallow, normalized, and flexible
- prefer objects over arrays
- avoid nesting objects, use ids to denote relationships
- any value that can be derived or calculated should not be stored in state
- name things relative to the domain, not visual elements: "addTodo" instead of "onClickButton"

### Repo 3 of 3: Integration (Selectors)
Now that we have the two pillars of an app in beautiful, maintainable, and decoupled forms, how do we combine them into an actual functioning app? How do we take the simple, flat, shallow state and use it to power views that demands rich, hierarchical, nested data?

#### Selectors, the unsung hero of app development
Selectors are functions that take state (nothing else), and return view-specific structures. For example, say our state had a collection of todos like this:

```json
{
   "#123": { "description": "buy groceries" },
   "#456": { "description": "book flight" }
}
```

But the view required an array of todos like this:

```json
[
   { "id": "#123", "description": "buy groceries" },
   { "id": "#456", "description": "book flight" }
]
```

Our selector would take the relevant state and transform it into the final form the view requires:

```javascript
import { state } from 'todo-redux-state';

export default function () {

	// get relevant state
	const { todos } = state;
	
	// generate view-specific structure
	return Object.keys(todos).map(key => {
		return {
			id: key,
			description: todos[key].description
		};
	});
}
```

Whenever the view (or other selectors) need the list of todos, they invoke the selector and the latest structure is returned. Since the selector is a function, it will always generate up to date structures, even when underlying state changes. Similarly, given the same state, the selector will always return the same value.

Sometimes selectors become popular and get called many times between state changes (by ui elements or other selectors). Every time they are called, they re-run and re-calculate using the same underlying state, returning the same results. With expensive selectors, this can quickly start to degrade the app. A common example would be the selector that returns the app's main list of "things" (todos, books, cars, movies, ...). This often involves transforming, sorting, filtering, and paginating a large set of data - not stuff you want running multiple times a frame:

```javascript
/*
* BAD - this selector is expensive and re-computes every time it is called
*/

import { state } from 'todo-redux-state';

export default function () {
	const { todos, searchPhrase } = state;
	
	return Object.keys(todos)
				
		// convert objects to array
		.map(key => {
			return { ...todos[key], id: key };
		})
		
		// filter out those that do not match search phrase
		.filter(todo => todo.description.indexOf(searchPhrase) >= 0)
		
		// sort
		.sort((a, b) => a.createdDate < b.createdDate ? -1 : 1);
}
```

What is needed is a function cache that returns the same results, given the same arguments - or what is known as [memoization](https://github.com/thinkloop/memoizerific). That way selectors can return values instantly, behaving like static properties. Since they are deterministic and purely based on state, it is very easy to memoize them. The pattern we use looks like this:

```javascript
/*
* GOOD - computations only happen when state changes
*/
import memoizerific from 'memoizerific';
import { state } from 'todo-redux-state';

// entry point, gathers state and runs memoized function
export default function () {
	
	// get relevant state
	const { todos, searchPhrase } = state;
	
	// run memoized function
	return selectTodos(todos, searchPhrase);
}

// memoized function that houses all computation
export const selectTodos = memoizerific(1)((todos, searchPhrase) => {
	
	// run expensive computation
	return Object.keys(todos)
      .map(key => {
      	return {
      		...todos[key],
      		id: key
      	};
      })
      .filter(todo => todo.description.indexOf(searchPhrase))
      .sort((a, b) => a.createdDate < b.createdDate ? -1 : 1);  
});
```

Computations are moved to a separate memoized function that only runs when `todos` or `searchPhrase` have changed, otherwise it instantly returns the cached result. Additionally, since cached results refer to the exact same object, they can be compared cheaply in react using strict equality to minimize re-renders.

### Run

To run it, clone the repo and start the webserver:

```
> git clone https://github.com/thinkloop/todo-app
> npm start

// open localhost url
```