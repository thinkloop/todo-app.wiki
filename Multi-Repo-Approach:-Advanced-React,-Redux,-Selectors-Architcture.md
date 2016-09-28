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
The problem is, it can be difficult to identify, and consistently adhere to, the right division of responsibilities - especially given the way we structure our apps. The current state-of-the-art is to have a monolithic ui project broken into folders that demarcate concerns (i.e. actions, components, etc.). The right code should go in the right folders, but the app runs with few repercussions either way (other than the gradual buildup of debilitating technical debt). Deciding on abstractions becomes a delicate skill-driven task of subtleties with little support or guidance. Eventually logic leaks between concerns, the lines muddy, the cycle repeats, and a refactor is required. I would argue that managing coupling is the single most difficult and important responsibility of a lead engineer or architect.

What if the process surrounding decoupling was more deliberate, and involved, than simply choosing where to paste code? What if the border between concerns was wide and glaring, clearly demarcating responsibilities? What if there were built-in architectural resiliency against coupling? 

### Multi Repo Approach
Multi repo projects are projects whose various logical components are physically separated into their own complete, runnable, stand-alone projects in their own repos. Each project exports a structured interface that can be imported and implemented by any other project. They are materially separate, as well as architecturally separate and work-flow separate. They have no knowledge of each other, and can be iterated and versioned independently of each other, by different teams, with differing skill-sets. The process of putting together a final app, becomes a process of integrating defined apis - a process of deliberately and judiciously introducing coupling to specific and isolated parts of an app.

### 3-Repo UIs (React, Redux, Selectors)
With the rise of structured micro-frameworks like [react](https://facebook.github.io/react/) and [redux](https://github.com/reactjs/redux), the ui has become especially well suited for a multi-repo approach. The rest of this article discusses building a ui using 3-repos, with a complete todo app example available on github: 

- [Todo App Repo](https://github.com/thinkloop/todo-app) (integration selectors)
  - [View Repo](https://github.com/thinkloop/todo-react-components) (react components)
  - [State Repo](https://github.com/thinkloop/todo-redux-state) (redux state)

### Repo 1 of 3: View (React Components)
React, and other component-based view frameworks, are very well suited for a system of extreme decoupling. They allow for the development of encapsulated data-driven ui elements that can be composed into a single, exportable top-level component. This makes it easy to isolate entire views that can later be imported by other projects. Here is how the todo view repo [exports its interface](https://github.com/thinkloop/todo-react-components/blob/master/src/todo-react-components.js):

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

The main `component` object is a top-level component that uses react to render to the dom. A simple one could look like this:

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

Changing `data` and re-rendering will update the view accordingly. Any possible state the view is capable of rendering is available by passing in the right `data`.

There are no backend services, or state containers or ajax requests or business logic in the view repo - only a hierarchy of react components responding to passed in data. The view is not even aware of other projects. It is built selfishly in isolation with the sole goal of modeling itself in the simplest way possible. This helps ensure that:

- component interfaces remain minimal
- component interfaces can be appropriately nested and hierarchical
- component logic is limited strictly to display concerns
- components are generalized and reusable for multiple purposes
- components can be developed with a smaller display-specific skill set

Since views only answers to themselves, they are free to model their data in the most convenient ways possible. Some tips to maintain a clean interface:

- de-structure objects into individual props as you descend down the hierarchy tree
- group inner component interfaces into higher-level objects as you climb up the hierarchy tree
- child components should have no consideration for parent components
- pass in any/all strings, labels, and text for more flexible component re-use
- name things with as little specificity as possible
- name things relative to ui elements not domain knowledge: "onClickButton" instead of "onClickAddTodo"
- prefer props over state
- only use local state for: forms, performance, temporary data, or special circumstances

### Repo 2 of 3: State (Redux State Container)
Redux is a state container. It is unrelated to views, or react, and can be used for many purposes. It manages the transformation of data based on defined actions. The key insight of redux is that it groups all changes of a particular part of state in the same place, regardless of what originating actions triggered them. This makes it easy to reason about changes in state over time. Like views, state does well being decoupled from any other parts of the app. This helps ensure that:

- state remains minimal
- state remains flat, flexible and easily transformable into varying shapes for different uses
- actions and transformations need only be concerned with their own needs
- state can be developed with a smaller skill set, independent of views
- state can be versioned and iterated independently of views

The state repo exports a simple interface that includes:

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

As each action completes, the `subscribe` callback will be invoked and the latest state will be logged to console.

The state container has no views or ui whatsoever. It must be developed programmatically using tests and other console-level tools. It is important that the structure and shape of state remain flexible and able to fulfill the needs of many potential implementing apps. Some tips on how to structure state:

- state should be flat, shallow, normalized, and flexible
- use ids to denote relationships between objects, do not nest objects
- state should be minimal, any value that can be derived or calculated should not be stored in state
- prefer generic objects over arrays
- generalize actions so they can be used for varying purposes
- name things relative to the domain, not visual elements: "addTodo" instead of "onClickButton"

### Repo 3 of 3: Integration (Selectors)

Now that the pillars of an app have been developed, both completely decoupled, clean, minimal, maintainable, independent sub-systems, how can we combine them into an actual functioning app? How do we take flat, denormalized, flexible data structures coming from state, and turn them into nested, hierarchical, normalized structures that the view demands? Enter *selectors*. 

Selectors are the unsung hero of app development. They are the glue the binds, the plumbers that deal with all the dirty work that brings everything to life. Coupling is the devil, but necessary to create anything of value - selectors contain and isolate this evil into a dedicated, focused, easy-to-reason-about layer of the app.

So what are selectors exactly?





A comprehensive test suite that programmatically defined the range of acceptable shapes for `data`. With these tools and structure, 

view can programatically drive backend requirements

The unsung hero of react-redux apps: SELECTORS