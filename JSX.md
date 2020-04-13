[JSX](https://reactjs.org/docs/introducing-jsx.html)

JSX stands for JavaScript XML.  
JSX allows us to write HTML in React.  

**JSX as a developer friendly version of XML/XSLT**
```
const name = 'John Doe';
const element = <h1>Hello, {name}</h1>;

ReactDOM.render(
  element,
  document.getElementById('root')
);
```