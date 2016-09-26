UIs can be seen as having two distinct parts: 
* **display:** components, html elements, layout, style, etc.
* **data:** text, labels, event handlers, class names, properties

Data populates displays and allows them to be interactive, while displays render visual elements on screen, and define the range of possible interactivity. An example of a data-driven button:

```javascript
// data
const data = {
  buttonLabel: 'Add Todo',
  buttonAction: () => data.todos.push({ id: 1, text: 'groceries' }),
  todos: []
};

// display
<button onclick={ data.buttonAction }>{ data.buttonLabel }</button>
```

It is very beneficial for displays and data to remain as decoupled and separate as possible. This allows for:

* easier display modification and reuse
* easier data modification and reuse
* lower maximum complexity of code
* separation of concerns
* separation of skills

Which lead to the most important goals of code design:
* fast iterability
* easy maintainability

The problem is, it can be difficult to identify, and continually adhere to, the right division of responsibilities with the way we structure our apps. The current state-of-the-art is to have a monolithic ui project broken into folders that demarcate various concerns (i.e. actions, components, etc.). Devs do the best they can deciding where to put new code based on patterns in existing code. Subtle sub-optimal decisions go unnoticed since there are no immediate repercussions (other than the gradual buildup of debilitating technical debt). Eventually logic leaks between concerns, the lines muddy, the process repeats, and a refactor is required. I would argue that managing coupling is the single most difficult and important task of senior engineers and architects.

What if the process surrounding such decisions was more deliberate, and involved, than simply choosing where to paste some code? What if the border between concerns was wide and glaring, clearly demarcating responsibilities? What if there was built-in architectural resiliency against coupling? 

Introducing multi repo uis.

### Multi Repo UIs
Multi repo uis are uis whose logical components are physically separated into stand-alone projects in their own repos, with well defined interfaces. Code for display would live in a display repo, with its own dependencies, requirements, style and versioning. Code for data handling would similarly live in a data repo, also with its own characteristics and style. Each would be completely unaware of the other, and each would export a structured interface that could be imported by any project that implemented them. Putting together an app becomes a process of integrating formal apis from various structured projects. Phrased differently, putting together an app becomes a process of deliberately and singularly coupling independent flexible systems in a structurally isolated part of the app. 


### 3-repo approach


This article discusses using multiple, separate, independent repos to develop a single web app - the 3-repo approach.



*A working implementation of all the concepts in this article can be found on github:*

*- Selectors: [todo-app](https://github.com/thinkloop/todo-app) (integration)*

*- State: [todo-redux-state](https://github.com/thinkloop/todo-redux-state) (redux container)*

*- View: [todo-react-components](https://github.com/thinkloop/todo-react-components) (react components)*



### View (React Components)

React is a view framework. It helps build encapsulated composable UI components that render on screen. Like any view layer, it is very beneficial for it to be as decoupled as possible from other parts of the app. This helps keep iteration fast, easy and cheap:

- components can be built selfishly, without concern for external constraints
- component interfaces can be minimal
- component interfaces can be nested, hierarchical, and rigid
- component logic is limited strictly to display concerns
- components are generalized and reusable for multiple purposes
- components can be developed with a smaller skill set that is display-specific
The more decoupled it is, the more pronounced each benefit becomes. So why not go extreme? Decouple the view so much, that it becomes a completely separate projectOne technique to maximize decoupling, is to separate the entire view-layer into its own independent project, with its own repo, and stand-alone demo app that showcases it. This would further increase decoupling by allowing:

- components to be iterated independently of other parts of the app
- components to be versioned independently of other parts of the app
- project dependencies to be minimized to only those required for display
- easier reuse for multiple apps
The project would export a top-level view component, that would be imported by a 3rd party implementer: 

```javascript

import { component } from 'my-components';

```

To render the ui, the top-level `component` would be invoked:

```javascript

// import the ui

import { component } from 'my-components';



const domElement = document.getElementById('app');

const state = {};



// render the entire ui in the specified dom element using the provided state

component(domElement, state);

```

For a complete example of an independent view project, see the [todo-react-components](https://github.com/thinkloop/todo-react-components) repo on github.



### State (Redux State Container)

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