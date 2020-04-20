* [Jest](https://jestjs.io/docs/en/getting-started.html)  
**npm install jest --global**
```
Let's get started by writing a test for a hypothetical function that adds two numbers. First, create a sum.js file:

function sum(a, b) {
  return a + b;
}
module.exports = sum;

Copy
Then, create a file named sum.test.js. This will contain our actual test:

const sum = require('./sum');

test('adds 1 + 2 to equal 3', () => {
  expect(sum(1, 2)).toBe(3);
});

Copy
Add the following section to your package.json:

{
  "scripts": {
    "test": "jest"
  }
}

Copy
Finally, run yarn test or npm run test and Jest will print this message:

PASS  ./sum.test.js
✓ adds 1 + 2 to equal 3 (5ms)
```
**jest my-test --notify --config=config.json**

* [Protractor](http://www.protractortest.org/#/)  
For acceptance testing, you can consider Protector.  
It's primarily an Angular tool built on top of Selenium and it comes with a nicer API.   
Fortunately, it's possible to configure it to work with React.  


