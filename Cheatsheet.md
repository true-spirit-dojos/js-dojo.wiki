[//]: # (To print this cheat sheet on Mac first convert it to HTML with 'generate-md --input cheatsheet.md' and then print it from the browser. Install generate-md with 'npm install -g markdown-styles'.)

## Arrays

```javascript
let arr = [2,3, 'test'];
arr[2] = 'Test';
```

## Objects

```javascript
let obj = {
    id: 1,
    firstName: 'Arnold',
    lastName: 'Schwarzenegger',
    getFullName: function () {
        return `${this.firstName} ${this.lastName}`;
    }
};


obj.id = 3;
```

## Scope und Variables
```javascript
// "original" 👴🏻 scopes: global and function scope
var i = 'five';

function enclosure() {
  var enclosed = 'me';
}

// fresh 🍓 new block scope
{
  let mutable = 'X';
  const immutable = 0;
  mutable = 'Y';
  {
    let mutable = 'Z';
  }
}
```

## Functions

```javascript
function add(a, b) {
    return a+b;
}
```

## Arrow Functions

```javascript
let timesTwo = (number) => {
    return number * 2
}

timesTwo = number => number * 2;

timesTwo(3);
```

## Spread Operator

```javascript
const args = ['Hallo', 'Welt', '!'];
console.log(...args); //Hallo Welt !

const obj1 = {a: 'a', b: 'b'};
const obj2 = {...obj1, c: 'c'};

console.log(obj2)  // {a: 'a', b: 'b', c: 'c'}
```

## Destructuring and rest

```javascript
const address = [221, 'Baker Street', 'London'];
const [ houseNo, , city ] = address;

const details = { firstName: 'Arnold', lastName: 'Mueller', age: 22 };
const { firstName, age } = details;

const numbers = [1, 2, 3];
const [ firstNumber, ...restOfTheNumbers ] = numbers;
```
## Classes und Inheritance
```javascript
class Student extends Person {
  constructor(name, school) {
    super(name);
    this.school = school;
  }
  
  makeParty() {
    this.school = null;
  }
}
```
## Promises und async/await
```javascript
slowDivide(5, 2)
  .then(result => slowDivide(result, 2))
  .then(result => console.log(`Result: ${result}`))
  .catch(error => console.log(`Error: ${error}`));

async function compute() {
  try {
    const result = await slowDivide(5, 2);
    console.log('Result:', result)
  }
  catch (error) {
    console.log('Error:', error)
  }
}
```