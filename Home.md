Welcome to the web-Dev-fundamentals wiki!

# What is DOM ? 
The DOM is a W3C (World Wide Web Consortium) standard.

The DOM defines a standard for accessing documents:

"The W3C Document Object Model (DOM) is a platform and language-neutral interface that allows programs and scripts to dynamically access and update the content, structure, and style of a document."

The W3C DOM standard is separated into 3 different parts:

Core DOM - standard model for all document types
XML DOM - standard model for XML documents
HTML DOM - standard model for HTML documents


# What is OOP? 

OOP (Object-oriented programming) is a [programming paradigm] based on the concept of "[objects] , which can contain [data] ) and [code]
 data in the form of [fields] (often known as [attributes]  or properties), and code, in the form of procedures (often known as [methods]

A common feature of objects is that procedures (or methods) are attached to them and can access and modify the object's data fields. In this brand of OOP, there is usually a special name such as [this] or self used to refer to the current object. In OOP, computer programs are designed by making them out of objects that interact with one another.
OOP languages are diverse, but the most popular ones are [class-based], meaning that objects are [instances]of [classes] which also determine their [types]


# HTML
 The HyperText Markup Language or HTML is the standard markup language for documents designed to be displayed in a web browser.
 HTML (HyperText Markup Language) is the most basic building block of the Web. It defines the meaning and structure of web content
HTML basic tags
* 1. Tag | Description
* 1. <!DOCTYPE> | Defines the document type
* 1. <html> | Defines an HTML document
* 1. <head> | Contains metadata/information for the document
* 1. <title> | Defines a title for the document
* 1. <body> | Defines the document's body
* 1. <h1> to <h6> | Defines HTML headings
* 1. <p> | Defines a paragraph
* 1. <br> | Inserts a single line break
* 1. <hr> | Defines a thematic change in the content
* 1. <!--...--> | Defines a comment


# What is CSS selector ? 
In CSS, selectors are patterns used to select the element(s) you want to style.

# What is a CSS pseudo-class
A CSS pseudo-class is a keyword added to a selector that specifies a special state of the selected element(s). For example, :hover can be used to change a button's color when the user's pointer hovers over it.

# JavaScript (Common collections, asynchronous, etc.)
Until ES6 (ECMAScript 2015), JavaScript objects and arrays were the most important data structures to handle collections of data. The developer community didn't have many choices outside of that. Even so, a combination of objects and arrays was able to handle data in many scenarios.
An object is created with curly braces {…} and a list of properties. A property is a key-value pair where the key must be a string and the value can be of any type.
On the other hand, arrays are an ordered collection that can hold data of any type. In JavaScript, arrays are created with square brackets [...] and allow duplicate elements.

we got two new data structures that address the shortcomings mentioned above: Map and Set

## Map
Map is a collection of key-value pairs where the key can be of any type. Map remembers the original order in which the elements were added to it, which means data can be retrieved in the same order it was inserted in.
In other words, Map has characteristics of both Object and Array:
Like an object, it supports the key-value pair structure.
Like an array, it remembers the insertion order.

## Set
A Set is a collection of unique elements that can be of any type. Set is also an ordered collection of elements, which means that elements will be retrieved in the same order that they were inserted in.
A Set in JavaScript behaves the same way as a mathematical set.


# What Is React?
React is a declarative, efficient, and flexible JavaScript library for building user interfaces. It lets you compose complex UIs from small and isolated pieces of code called “components”.

React has a few different kinds of components, but we’ll start with React.Component subclasses:

# React components
Components let you split the UI into independent, reusable pieces, and think about each piece in isolation. This page provides an introduction to the idea of components.  
Conceptually, components are like JavaScript functions. They accept arbitrary inputs (called “props”) and return React elements describing what should appear on the screen.
 
##  props
Props is short for properties and they are used to pass data between React components. React’s data flow between components is uni-directional (from parent to child only).
A component takes in parameters, called props (short for “properties”), and returns a hierarchy of views to display via the render method.

Props are used to pass data, whereas state is for managing data. Data from props is read-only, and cannot be modified by a component that is receiving it from outside. State data can be modified by its own component, but is private (cannot be accessed from outside) 

React has another special built-in object called state, which allows components to create and manage their own data. So unlike props, components cannot pass data with state, but they can create and manage it internally.

`function Welcome(props) {`
  `return <h1>Hello, {props.name}</h1>;`
`}`
This function is a valid React component because it accepts a single “props” (which stands for properties) object argument with data and returns a React element. We call such components “function components” because they are literally JavaScript functions.


## Lifecycle of components
In applications with many components, it’s very important to free up resources taken by the components when they are destroyed.
Each component in React has a lifecycle which you can monitor and manipulate during its three main phases.
The three phases are: Mounting, Updating, and Unmounting.
Mounting means putting elements into the DOM.
React has four built-in methods that gets called, in this order, when mounting a component:
constructor()
getDerivedStateFromProps()
render()
componentDidMount()
Updating: Updating is the stage when the state of a component is updated and the application is repainted.
Unmounting: As the name suggests Unmounting is the final step of the component lifecycle where the component is removed from the page.
The render() method is required and will always be called, the others are optional and will be called if you define them.

## React Router
React Router is a fully-featured client and server-side routing library for React, a JavaScript library for building user interfaces. React Router runs anywhere React runs; on the web, on the server with node.js, and on React Native.

# NodeJS
Node.js® is a JavaScript runtime built on Chrome's V8 JavaScript engine.

Node. js is primarily used for non-blocking, event-driven servers, due to its single-threaded nature. It's used for traditional web sites and back-end API services, but was designed with real-time, push-based architectures in mind.
Node.js can generate dynamic page content
Node.js can create, open, read, write, delete, and close files on the server
Node.js can collect form data
Node.js can add, delete, modify data in your database

## NodeJS Module
Module in Node.js is a simple or complex functionality organized in single or multiple JavaScript files which can be reused throughout the Node.js application.

Node.js Module Types
Node.js includes three types of modules:
### Core Modules


Core Module | Description
http | http module includes classes, methods and events to create Node.js http server.
url | url module includes methods for URL resolution and parsing.
querystring | querystring module includes methods to deal with query string.
path | path module includes methods to deal with file paths.
fs | fs module includes classes, methods, and events to work with file I/O.
util | util module includes utility functions useful for programmers.

### Local Modules
### Third Party Modules


##JWT
JSON Web Tokens (JWT) According to [jwt.io](https://jwt.io/introduction/), JWT is an open standard claims representation format that defines a compact way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with HMAC algorithm) or a public-private key pair using RSA.
We can use JWTs in the following cases.
1. Authorization
When the user logs-in to a website, the authorization server provides him with an access token that can be used to access routes, services and resources. This access token can be a JWT.
Nowadays, JWT is widely used in single sign-on feature, as JWT is compact as compared to XML based standards such as SAML and it can be easily passed in HTML and HTTP environments.
2. Information exchange
JWT contains three elements — header, payload and signature/encryption data.


## Redux
Redux is a predictable state container for JavaScript apps.
Redux is an add-on to React.
It helps you write applications that behave consistently, run in different environments (client, server, and native), and are easy to test. On top of that, it provides a great developer experience, such as [live code editing combined with a time traveling debugger] You can use Redux together with [React](https://reactjs.org/), or with any other view library. It is tiny (2kB, including dependencies), but has a large ecosystem of addons available.

Passing Data Between Adjacent Components is much easier.

## OAuth 2.0
OAuth 2.0 is the industry-standard protocol for authorization. OAuth 2.0 focuses on client developer simplicity while providing specific authorization flows for web applications, desktop applications, mobile phones, and living room devices. This specification and its extensions are being developed within the [IETF OAuth Working Group](https://www.ietf.org/mailman/listinfo/oauth).