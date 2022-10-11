![](https://global-uploads.webflow.com/619e15d781b21202de206fb5/6316d9e765cd53d9937e2b6a_The-Testing-Pyramid-Simplified-for-One-and-All-p-800.webp)

## Testing JavaScript applications

There are various testing libraries for your React components. If you entering the React ecosystem with a Node.js background, you may be familiar with Mocha, Chai and Sinon to test JavaScript applications. Whereas Mocha is your test runner, Chai will be your assertion library. Sinon can be used optionally to test your JavaScript logic with spies, stubs, and mocks. Actually all three testing libraries can be used to test React applications as well: [How to test React components with Mocha, Chai and Enzyme](https://www.robinwieruch.de/react-testing-mocha-chai-enzyme-sinon/). Another library called Enzyme is added to the mix to render React components. Still everything would run within Mocha and Chai is used as assertion library.

However, if you really want to test React components the idiomatic way, you will not get around Jest. Jest was released by Facebook to test React components and brings the combined power of Mocha, Chai, Sinon and more. It is a test runner, assertion library, and offers spies, stubs and mocks as well. Jest can be combined with Enzyme or React Testing Library to test your React components in an even more powerful way.

Jest + React Testing Library:
- [How to test React components with React Testing Library](https://www.robinwieruch.de/react-testing-library/)

Jest + Enzyme:
- [How to test React components with Jest](https://www.robinwieruch.de/react-testing-jest/)
- [How to test React components with Jest & Enzyme](https://www.robinwieruch.de/react-testing-jest-enzyme/)

As you can see, there are various ways to test React components:

* Mocha, Chai, Sinon + Enzyme: If you are coming from a Node.js environment.
* Jest + Enzyme/React Testing Library: If you want to test the more idiomatic way.

## Unit tests

Unit test test a piece (e.g. component) in isolation.

## Integration tests

Integration tests ensure that the piece (component) works in its context with other pieces (components).
## Snapshot tests

## E2E tests (end-to-end)

E2E tests are testing your application in a browser environment.

## Links

- https://www.robinwieruch.de/react-testing-tutorial/