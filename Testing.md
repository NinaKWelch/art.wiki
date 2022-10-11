![](https://global-uploads.webflow.com/619e15d781b21202de206fb5/6316d9e765cd53d9937e2b6a_The-Testing-Pyramid-Simplified-for-One-and-All-p-800.webp)

## Testing JavaScript applications

To test React components the idiomatic way, you will not get around Jest. It is a test runner, assertion library, and offers spies, stubs and mocks as well. Jest can be combined with Enzyme or React Testing Library to test your React components in an even more powerful way.

Jest + React Testing Library:
- [How to test React components with React Testing Library](https://www.robinwieruch.de/react-testing-library/)

Jest + Enzyme:
- [How to test React components with Jest](https://www.robinwieruch.de/react-testing-jest/)
- [How to test React components with Jest & Enzyme](https://www.robinwieruch.de/react-testing-jest-enzyme/)

In addition, you may want to end-to-end test your React applications as well. Cypress the best option to conduct these kinds of tests: [How to test React components E2E with Cypress](https://www.robinwieruch.de/react-testing-cypress/).

Last but not least, to get the most out of your tests in an automated environment, you may want to use continuous integration (CI) to run your tests before deploying your JavaScript application. A CI offers you additional powerful features, knowing every time whether your build or tests fails, but also report the test coverage of your entire application:

* [How to set up Continuous Integration for JavaScript](https://www.robinwieruch.de/javascript-continuous-integration/)
* [How to set up JavaScript Test Coverage](https://www.robinwieruch.de/javascript-test-coverage/)

Recommended test stack would be Jest + Enzyme/React Testing Library for unit/integration tests and Cypress for end-to-end tests. Then add testing coverage to the mix and connect your application to your favorite CI to run your tests in the cloud as well.

## Unit tests

Unit tests test a piece (e.g. component) in isolation.

### Jest

Jest is a test runner, which gives you the ability to run tests with Jest from the command line. In addition, Jest offers you functions for test suites, test cases, and assertions.

Jest offers you the describe-block as the test suite and the test-block (which also can be named `it` instead of `test`) is the test case. A test suite can have multiple test cases and a test case doesn't have to be in a test suite. What you put into the test cases are called **assertions** (e.g. expect in Jest) which either turn out to be successful (green) or erroneous (red). 

```
describe('true is truthy and false is falsy', () => {
  test('true is truthy', () => {
    expect(true).toBe(true);
  });

  test('false is falsy', () => {
    expect(false).toBe(false);
  });
});
```

If you put this test suite and the test case with its assertions in a _test.js_ file, Jest will automatically pick it up for you when running `npm test`. When we run the test command, Jest's test runner matches all files with a _test.js_ suffix by default. You could configure this matching pattern and others things in a custom Jest configuration file.

If you are using create-react-app, Jest (and React Testing Library) comes by default with the installation. If you are using a [custom React setup](https://www.robinwieruch.de/minimal-react-webpack-babel-setup/), you need to [install and set up Jest](https://www.robinwieruch.de/react-testing-jest/) (and React Testing Library) yourself.

### [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)

React Testing Library, in contrast to Jest, is one of the testing libraries to test React components. Another popular one in this category is Enzyme. 

RTL's render function takes any JSX to render it. Afterward, you should have access to the React component in your test. To convince yourself that it's there, you can use RTL's debug function:

```
import React from 'react';
import { render, screen } from '@testing-library/react';

import App from './App';

describe('App', () => {
  test('renders App component', () => {
    render(<App />);

    screen.debug();
  });
});
```

After running your test on the command line, you should see the HTML output of your App component. Always use RTL's debug function if you don't really know what's the rendered output of RTL's render function. After you know about the HTML structure, you can start to select elements with RTL's screen object's functions.

The selected element can then be used for user interactions or assertions. Whereas a string argument is used for the exact match, a regular expression can be used for a partial match which is often more convenient:

```
// exact text: Search:

// implicit assertion
// because getByText would throw error
// if element wouldn't be there
screen.getByText('Missing text');

// explicit assertion
// recommended
expect(screen.getByText('Search:')).toBeInTheDocument();

// fails
expect(screen.getByText('Search')).toBeInTheDocument();

// succeeds
expect(screen.getByText(/Search/)).toBeInTheDocument();

// The getByText function is only one of many types of search functions in React Testing Library
```

While Text is often the common way to select elements with React Testing Library, another strong is Role with _getByRole_. The getByRole function is usually used to retrieve elements by [aria-label attributes](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques/Using_the_aria-label_attribute). However, there are also [implicit roles on HTML elements](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles) -- like button for a button element. Thus you can select elements not only by visible text, but also by their accessibility role with React Testing Library.

A neat feature of getByRole is that [it suggests roles if you provide a role that's not available](https://twitter.com/rwieruch/status/1260912349978013696). 

```
screen.getByRole('')
```

Response:

```
Unable to find an accessible element with the role ""

Here are the accessible roles:

document:

Name "":
<body />

--------------------------------------------------
textbox:

Name "Search:":
<input
  id="search"
  type="text"
  value=""
/>

--------------------------------------------------
```

## Integration tests

Integration tests ensure that the piece (component) works in its context with other pieces (components).
## Snapshot tests

## E2E tests (end-to-end)

E2E tests are testing your application in a browser environment.

## Links

- https://www.robinwieruch.de/react-testing-tutorial/
- https://www.robinwieruch.de/react-testing-library/
