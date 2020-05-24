[react-and-spring-data-rest](https://spring.io/guides/tutorials/react-and-spring-data-rest/)

[Tutorial](https://www.springboottutorial.com/spring-boot-react-full-stack-crud-maven-application)

---

[MERN](https://blog.cloudboost.io/creating-your-first-mern-stack-application-b6604d12e4d3). 
```
npm i axios babel-cli body-parser express mongoose nodemon react-bootstrap react-modal react-router-dom --SAVE
```
* axios will be used to send requests to server to fetch or insert data.
* react-bootstrap lets us use bootstrap components with React.
* react-modal lets us create a modal dialog in React.
* react-router-dom lets us use React router.

[Spring Boot+React](https://medium.com/coding-crackerjack/spring-boot-and-reactjs-a50367d56521)

index.js
```
import React from 'react';
import ReactDOM from 'react-dom';
import { HashRouter } from 'react-router-dom'
import Routes from './routes'
ReactDOM.render(
  <HashRouter>
    <Routes />
  </HashRouter>, document.getElementById('root')
);
```


