<IMG  src="https://jestjs.io/img/opengraph.png"  alt="Jest · 🃏 Delightful JavaScript Testing"/>Jest is basically just a nice testing framework you can use for Javascript/React projects which was made by Facebook (the same people who made React). 

Very good series on Jest - https://www.youtube.com/watch?v=b3VJVwQzw_Q

Jest will look to run any tests in files called **XXX.test.js**. Not sure if .jsx is supported but that doesn't look necessary. 

Most of the testing is done via **assertion testing** - this is basically just comparing the value we have vs the value we _think_ we should have.

Example of a super simple Jest test;
```
~~~ App.test.js ~~~

test("Fake Test", () => {
    expect(true).toBeTruthy();
})
```

Jest can mock data and functions as well for test cases. As well as mocking there is something called **snapshot testing** which essentially takes a picture of a rendered component and compares it to any future renders to make sure it looks correct still.

There are also quite a lot CLI tools in Jest which make running tests and seeing test outputs simpler - 

![image.png](https://takashimigrationtest.blob.core.windows.net/wiki-attachments/682bc719-5bd4-403c-a7f8-bba2f23d9e97.png)

## Writing an assertion Unit test

A unit test is basically just a test of a component or function by itself, without the need for any mocking or other functionality. Basically most tests won't be unit tests, but it is good to know about.

We have a function in App.js which adds 2 numbers together, and we want to test that for some reason.
![image.png](https://takashimigrationtest.blob.core.windows.net/wiki-attachments/0bdc9a82-c84f-4ad9-b7e5-231b357e9902.png)
We need to make sure to add the _export_ tag to the function so we can import it in App.test.js.
![image.png](https://takashimigrationtest.blob.core.windows.net/wiki-attachments/f1ef0ce7-5627-49c2-b37d-b7fa4c7290e0.png)
Here we have imported the function and written a test called "Add Test" to assert that adding 1 and 2 is equal to 3 in our function. The code should be pretty self-explanatory and the test passes.

To even run the test in the first place we run `npm test` but we should define what `npm test` even means - We can do this in `package.json` and specify what Jest command to call when we test. There are a lot of different arguments, but `jest --watchAll` just runs all our tests so that is a good shout.
![image.png](https://takashimigrationtest.blob.core.windows.net/wiki-attachments/11030d1d-2b11-4abc-8922-cd781a029452.png)

## Snapshot testing example

React has a useful functionality, called 'snapshots'. Essentially, the test will render your component, then save a copy of it to a directory called \_\_snapshots\_\_. Then, the next time the test is run, it will compare the component rendered in the test to the one in the snapshot, and fail if they don't match.

If the changes to your component are deliberate, you can then run jest <Test File Name> -u, and it will update the snapshot to be the new version.

Example NavBar test:

```
test('NavBar component renders', () => {
    let links: Array<INavLink> = [{link: "/#", text: "Home"}]

    let btns: Array<INavBtn> = [{
        link: "logout",
        text: "Sign Out",
        color: "primary"
    }]

    const navBar: INavBar = {
        links: links,
        buttons: btns
    }

    const testNavBar = renderer.create(
        <NavBar {...navBar}/>
    )

    const navBarJson = testNavBar.toJSON();

    expect(navBarJson).toMatchSnapshot();
});
```

## Apollo Testing Example

When running unit tests, you probably don't want to run against a live server. If something goes wrong with the server, or the data there changes, you don't want the app tests to fail.

Instead, we use something called a 'MockedProvider'. This is a component provided by Apollo, which acts like an ApolloProvider, but instead of connecting to an Apollo server, it allows you to specify a set of test data to return when it gets queried.

Here's a basic example:

```
import React from 'react';
import { GraphQLExample, GQL_EXAMPLE_QUERY } from './GraphQLExample';
import { MockedProvider } from '@apollo/client/testing';
import { render, waitFor, screen } from "@testing-library/react";

const dataMocks = [
    {
        request: {
            query: GQL_EXAMPLE_QUERY,
        },
        result: {
            data: {
                restaurants: [
                    { id: '1', name: 'Restaurant 1' },
                    { id: '2', name: 'Restaurant 2' }
                ],
            },
        },
    },
];

it('GraphQLExample component renders loading notification', async () => {
    const { container } = render(
        <MockedProvider mocks={dataMocks} addTypename={false}>
            <GraphQLExample />
        </MockedProvider>
    );

    expect(container).toMatchSnapshot();
});
```

We define a dataMocks object, which just tells us what the mock Apollo server will return if the query GQL_EXAMPLE_QUERY gets passed it.

We then render the component we're testing (GraphQLExample), wrapping it in a MockedProvider with the mocks passed in. This means the GraphQL call in GraphQLExample will get data from the mock server, but treat it like real data.

We then check the container matches a snapshot. In this case, it'll still be in a loading state, so GraphQLExample will just be the word 'loading'.

To check if the component properly works, you'll also need to wait for results to get back. To do this, add the following line after the render:

```
await waitFor(() => screen.getByText("Restaurant 1"));
```

This says we should wait until the text 'Restaurant 1' appears somewhere in the display.

