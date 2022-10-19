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
textbox...
```

So quite often it isn't necessary to assign **aria roles** to HTML elements explicitly for the sake of testing, because the DOM already has implicit roles attached to HTML elements. This is what makes _getByRole_ a strong contender to the _getByText_ search function from RTL.

### Search Types

There are other search types besides _getByText_ and _getByRole_ which are more element specific:

- LabelText: getByLabelText: `<label for="search" />`
- PlaceholderText: getByPlaceholderText: `<input placeholder="Search" />`
- AltText: getByAltText: `<img alt="profile" />`
- DisplayValue: getByDisplayValue: `<input value="JavaScript" />`

And there is the last resort search type TestId with _getByTestId_ where one needs to assign **data-testid attributes** in the source code's HTML.

### Search Variants

In contrast to search types, there exist search variants as well. One of the search variants in React Testing Library is _getBy_ which is used for _getByText_ or _getByRole_. This is also the search variant which is used **by default** when testing React components.

Two other search variants are queryBy and findBy; which both can get extended by the same search types that getBy has access to. For example, queryBy with all its search types:

* queryByText
* queryByRole
* queryByLabelText
* queryByPlaceholderText
* queryByAltText
* queryByDisplayValue

And findBy with all its search types:

* findByText
* findByRole
* findByLabelText
* findByPlaceholderText
* findByAltText
* findByDisplayValue

_getBy_ throws an error before we can make the assertion. In order to assert elements which aren't there, we can exchange getBy with queryBy

```
// fails
expect(screen.getByText(/Searches for JavaScript/)).toBeNull();

// succeeds
expect(screen.queryByText(/Searches for JavaScript/)).toBeNull();
```

The _findBy_ search variant is used for asynchronous elements which will be there eventually.

If we want to test the component over the stretch of its first render to its second render due to the resolved promise, we have to write an async test, because we have to wait for the promise to resolve asynchronously.

```
expect(screen.queryByText(/Signed in as/)).toBeNull();

screen.debug();

expect(await screen.findByText(/Signed in as/)).toBeInTheDocument();

screen.debug();
```

After its initial render, we assert that the "Signed in as" text is not there by using the queryBy instead of the getBy search variant. Then we await the new element to be found, and it will be found eventually when the promise resolves and the component re-renders again.

***
For any element that isn't there yet but will be there eventually, use _findBy_ over _getBy_ or _queryBy_. If you assert for a missing element, use _queryBy_. Otherwise default to _getBy_.
***

All search variants can be extended with the All word:

* getAllBy
* queryAllBy
* findAllBy

All these return an array of elements and can be associated with the search types again.

### Assertive Functions

Assertive functions happen on the right hand-side of your assertion. RTL extends [Jest API](https://github.com/testing-library/jest-dom) with its own assertive functions like _toBeInTheDocument_.

* [toBeDisabled](https://github.com/testing-library/jest-dom#tobedisabled)
* [toBeEnabled](https://github.com/testing-library/jest-dom#tobeenabled)
* [toBeEmptyDOMElement](https://github.com/testing-library/jest-dom#tobeemptydomelement)
* [toBeInTheDocument](https://github.com/testing-library/jest-dom#tobeinthedocument)
* [toBeInvalid](https://github.com/testing-library/jest-dom#tobeinvalid)
* [toBeRequired](https://github.com/testing-library/jest-dom#toberequired)
* [toBeValid](https://github.com/testing-library/jest-dom#tobevalid)
* [toBeVisible](https://github.com/testing-library/jest-dom#tobevisible)
* [toContainElement](https://github.com/testing-library/jest-dom#tocontainelement)
* [toContainHTML](https://github.com/testing-library/jest-dom#tocontainhtml)
* [toHaveAccessibleDescription](https://github.com/testing-library/jest-dom#tohaveaccessibledescription)
* [toHaveAccessibleName](https://github.com/testing-library/jest-dom#tohaveaccessiblenamen)
* [toHaveAttribute](https://github.com/testing-library/jest-dom#tohaveattribute)
* [toHaveClass](https://github.com/testing-library/jest-dom#tohaveclass)
* [toHaveFocus](https://github.com/testing-library/jest-dom#tohavefocus)
* [toHaveFormValues](https://github.com/testing-library/jest-dom#tohaveformvalues)
* [toHaveStyle](https://github.com/testing-library/jest-dom#tohavestyle)
* [toHaveTextContent](https://github.com/testing-library/jest-dom#tohavetextcontent)
* [toHaveValue](https://github.com/testing-library/jest-dom#tohavevalue)
* [toHaveDisplayValue](https://github.com/testing-library/jest-dom#tohavedisplayvalue)
* [toBeChecked](https://github.com/testing-library/jest-dom#tobechecked)
* [toBePartiallyChecked](https://github.com/testing-library/jest-dom#tobepartiallychecked)
* [toHaveErrorMessage](https://github.com/testing-library/jest-dom#tohaveerrormessage)
* toBeEmpty is deprecated, use toBeEmptyDOMElement instead
* toBeInTheDOM is deprecated, use toBeInTheDocument or toContainElement instead
* toHaveDescription is deprecated, use toHaveAccessibleDescription instead

### Fire Event

We can use RTL's _fireEvent_ function to simulate interactions of an end user.

```
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';

import App from './App';

describe('App', () => {
  test('renders App component', () => {
    render(<App />);

    screen.debug();

    fireEvent.change(screen.getByRole('textbox'), {
      target: { value: 'JavaScript' },
    });

    screen.debug();
  });
});
```

The _fireEvent_ function takes an element (here the input field by _textbox_ role) and an event (here an event which has the value "JavaScript"). The debug function's output should show the HTML structure before and after the event; and you should see that the new value of the input field gets rendered appropriately.

If your component is involved in an asynchronous task, we need to make sure that our components handles it. Often this can be done with RTL's act function, but this time we just need to wait for the user to resolve.

```
// wait for the user to resolve
// needs only be used in our special case
await screen.findByText(/Signed in as/);

expect(screen.queryByText(/Searches for JavaScript/)).toBeNull();

fireEvent.change(screen.getByRole('textbox'), {
  target: { value: 'JavaScript' },
});

expect(screen.getByText(/Searches for JavaScript/)).toBeInTheDocument()
```

### User Event

React Testing Library comes with an extended user event library which builds up on top of the fireEvent API. The _userEvent API_ mimics the actual browser behaviour more closely than the _fireEvent API_. For example, a `fireEvent.change()` triggers only a change event whereas `userEvent.type` triggers a change event, but also keyDown, keyPress, and keyUp events.

```
import React from 'react';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

import App from './App';

describe('App', () => {
  test('renders App component', async () => {
    render(<App />);

    // wait for the user to resolve
    await screen.findByText(/Signed in as/);

    expect(screen.queryByText(/Searches for JavaScript/)).toBeNull();

    await userEvent.type(screen.getByRole('textbox'), 'JavaScript');

    expect(
      screen.getByText(/Searches for JavaScript/)
    ).toBeInTheDocument();
  });
});
```

Whenever possible, use _userEvent _over _fireEvent_ when using RTL (note: _userEvent_ may not include all the features of _fireEvent_).

### Callback Handlers



## Integration tests

Integration tests ensure that the piece (component) works in its context with other pieces (components).
## Snapshot tests

## E2E tests (end-to-end)

E2E tests are testing your application in a browser environment.

## Links

- https://www.robinwieruch.de/react-testing-tutorial/
- https://www.robinwieruch.de/react-testing-library/
- https://fullstackopen.com/en/part5/testing_react_apps

## Dependencies
- https://testing-library.com/
