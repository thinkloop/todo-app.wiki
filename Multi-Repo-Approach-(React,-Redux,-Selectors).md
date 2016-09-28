*A full implementation of all the concepts in this article can be found on github: [todo-app](https://github.com/thinkloop/todo-app), [todo-redux-state](https://github.com/thinkloop/todo-redux-state), [todo-react-components](https://github.com/thinkloop/todo-react-components)*

***

### Views vs. Data
UIs can be seen as having two distinct parts: 
* **views:** components, html elements, layout, style, etc.
* **data:** text, labels, event handlers, class names, properties, etc.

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

* easier modification and reuse of views
* easier modification and reuse of data
* lower maximum complexity of code
* separation of concerns
* separation of skills

Which lead to the most important goals of code design:
* fast iterability
* easy maintainability

### Coupling is the Devil
The problem is, sometimes it can be difficult to identify, and consistently adhere to, the right division of responsibilities - especially given the way we structure our apps. The current state-of-the-art is to have a monolithic ui project broken into folders that demarcate concerns (i.e. actions, components, etc.). The right code should go in the right folders, but the app runs with few repercussions either way (other than the gradual buildup of debilitating technical debt). Deciding on abstractions becomes a delicate skill-driven task of subtleties with little support or guidance. Eventually logic leaks between concerns, the lines muddy, the cycle accelerates, and a refactor is required. I would argue that managing coupling is the single most difficult and important responsibility of a lead engineer or architect.

What if the process surrounding decoupling was more deliberate, and involved, than simply choosing where to paste code? What if the border between concerns was wide and glaring, clearly demarcating responsibilities? What if there was built-in architectural resiliency against coupling? 

### Multi Repo Approach
Multi repo projects are projects whose various logical components are physically separated into their own complete, runnable, stand-alone projects in their own repos. Each project exports a structured interface that can be imported and implemented by any other project. They are materially separate, as well as architecturally separate and work-flow separate. They have no knowledge of each other, and can be iterated and versioned independently of each other, by different teams, with differing skill-sets. The process of putting together a final app, becomes a process of integrating defined apis; a process of deliberately and judiciously introducing coupling to specific and isolated parts of an app.

### 3-Repo UIs (React, Redux, Selectors)
With the rise of structured micro-frameworks like [react](https://facebook.github.io/react/) and [redux](https://github.com/reactjs/redux), the ui has become especially well suited for a multi-repo approach. The rest of this article discusses tips and strategies for building a ui using a 3-repo approach. Also see a full todo app example on github: 

* [Todo App Repo](https://github.com/thinkloop/todo-app) (integration selectors)
  * [View Repo](https://github.com/thinkloop/todo-react-components) (react components)
  * [State Repo](https://github.com/thinkloop/todo-redux-state) (redux state)

#### Repo 1 of 3: View (React Components)
React, and other component-based view frameworks, are especially well suited for a system of extreme decoupling. They allow for the development of encapsulated data-driven ui elements that can be composed into a single, exportable top-level component. This makes it easy to isolate the view into a dedicated repo that can be imported by other projects. Here is how the todo app view [exports its interface](https://github.com/thinkloop/todo-react-components/blob/master/src/todo-react-components.js):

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

The main `component` object is the final top-level component that uses react to render to the dom. A simplified version of it could look like this:

```javascript
import React from 'react';
import { render } from 'react-dom';

import TodosPage from './todos/todos-page';

export default function (appElement, data) {
	let page = <TodosPage
			className="todos-page"
			{ ...data.todos }
			siteHeader={ data.siteHeader }
		/>;

	// render to dom using react
	render(page, appElement);
}
```

It accepts an html element, and a generic `data` object as input. The `data` object contains any and all data the view might need. Here is an example of `data` for the todo app:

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

Updating `data` and re-rendering will update the view. Any possible state the view is capable of should be renderable given the right `data`.

There are no backend services, or state containers or ajax requests or business logic in the view repo - only a hierarchy of react components. Adding a feature is strictly a task of enhancing generalized components. The view should have zero knowledge of any other projects that might implement it.


- components can be built selfishly, without concern for external constraints
- component interfaces can be minimal
- component interfaces can be nested, hierarchical, and rigid
- component logic is limited strictly to display concerns
- components are generalized and reusable for multiple purposes
- components can be developed with a smaller skill set that is display-specific


- components to be iterated independently of other parts of the app
- components to be versioned independently of other parts of the app
- project dependencies to be minimized to only those required for display
- easier reuse for multiple apps







#### State Repo (Redux State Container)
Redux is a state container. It is unrelated to views, or react, and can be used for many purposes. It manages the transformation of data based on defined actions. The key insight of redux is that it groups all changes of a particularly part of state in the same place, regardless of what originating actions triggered them. This makes it easier to reason about changes in state over time. Like views, the state container does well being decoupled from any other parts of the app: 

actions and transformations need only be concerned with their own needs
state can remain flat, flexible and easily transformable into varying shapes for different uses
state can be developed with a smaller skill set, independent of display
To that end, the state container can also be separated into an independent project, complete with its own repo. This would additionally allow for:

state to be iterated independently of other parts of the app
state to be versioned independently of other parts of the app
project dependencies to be minimized to only those required for state
easier reuse with multiple uis
For a complete example of an independent state project, see the [todo-redux-state](https://github.com/thinkloop/todo-redux-state) repo on github.

### Selectors (Integration)

Now that the pillars of an app have been developed, both completely decoupled, clean, minimal, maintainable, independent sub-systems, how can we combine them into an actual functioning app? How do we take flat, denormalized, flexible data structures coming from state, and turn them into nested, hierarchical, normalized structures that the view demands? Enter *selectors*. 

Selectors are the unsung hero of app development. They are the glue the binds, the plumbers that deal with all the dirty work that brings everything to life. Coupling is the devil, but necessary to create anything of value - selectors contain and isolate this evil into a dedicated, focused, easy-to-reason-about layer of the app.

So what are selectors exactly?





A comprehensive test suite that programmatically defined the range of acceptable shapes for `data`. With these tools and structure, 

view can programatically drive backend requirements

The unsung hero of react-redux apps: SELECTORS