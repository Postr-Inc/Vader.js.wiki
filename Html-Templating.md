# Templating with `Vader.Component.html`

The `Vader.Component.html` method is a powerful tool for enhancing your template development in Vader.js. This method allows you to create HTML templates with ease and provides various features to simplify your templating process. In this wiki entry, we'll explore the capabilities of this method, including class validation and ternary operators.

## Overview

The `Vader.Component.html` method is used within Vader.js components to generate HTML content. It takes a template string and an array of arguments, allowing you to create dynamic templates for your components.

```javascript
html(strings, ...args)
```

## Key Features

### 1. String Interpolation

The method supports string interpolation, enabling you to embed dynamic values within your HTML templates. You can define placeholders in the template string and provide values through the `args` array.

Example:

```javascript
const name = "John";
const greeting = Vader.Component.html`Hello, ${name}!`;
```

### 2. DOM Parsing

The method parses the generated HTML template into a DOM structure using the `DOMParser`. This allows you to work with the HTML elements programmatically.

### 3. Ref Attribute

You can use the `ref` attribute in your HTML elements to assign them to variables in your component. This makes it easier to access and manipulate DOM elements within your component logic.

Example:

```javascript
const button = Vader.Component.html`<button ref="myButton">Click me</button>`;

const button = Vader.useRef('button')
```


### 5. Class Attribute Handling and Validation

The method provides advanced handling for class attributes. It validates class names to ensure they are in camelCase format. If you attempt to use the `class` attribute, which is not recommended, it will throw an error suggesting the use of `className` instead.

Additionally, it checks if class-related comments (`<!-- #vader-allow_class -->` or `<!-- #vader-class-ignore -->`) are present in the document's outer HTML. This allows you to control class attribute behavior based on environment and configuration.

### 6. Routing and File Paths

Simplify routing and file path handling by using relative paths within your templates. For example, you can use `/public/path` to reference a file in the public directory, and it will be automatically resolved to the correct URL (`window.location.origin + pathname + /public/path`).

### 7. Component Content Container

The method checks if the generated HTML contains a component content container (`<div data-component="componentName">`). If not found, it automatically wraps the content to ensure proper component rendering.

### 8. Ternary Operators (Conditional Rendering)

You can use ternary operators (`?`) within your template strings to conditionally include or exclude elements based on specific conditions. This enables dynamic and conditional rendering of HTML elements within your templates.

Example:

```javascript
const isAdmin = true;
const template = Vader.Component.html`
  <div>
    <p>Welcome ${isAdmin ? 'Admin' : 'User'}</p>
  </div>
`;
```

## Example Usage

Here's an example of how you can use class validation and ternary operators within the `Vader.Component.html` method:

```javascript
const isValidClassName = true;
const isAdmin = true;

const template = Vader.Component.html`
  <div>
    <p class="${isValidClassName ? 'validClass' : 'invalidClass'}">
      Welcome ${isAdmin ? 'Admin' : 'User'}
    </p>
  </div>
`;

// Append the template to the DOM
document.body.innerHTML = template;
```

This example showcases class validation, where `isValidClassName` determines whether a valid class name is applied, and conditional rendering based on the `isAdmin` variable.

Incorporate these features into your Vader.js components to create dynamic and flexible HTML templates.
