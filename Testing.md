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

Unit test test a piece (e.g. component) in isolation.

## Integration tests

Integration tests ensure that the piece (component) works in its context with other pieces (components).
## Snapshot tests

## E2E tests (end-to-end)

E2E tests are testing your application in a browser environment.

## Links

- https://www.robinwieruch.de/react-testing-tutorial/