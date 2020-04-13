[Axios](https://alligator.io/react/axios-react/)

lightweight HTTP client  

```
import React from 'react';

import axios from 'axios';

export default class PersonList extends React.Component {
  state = {
    persons: []
  }

  componentDidMount() {
    axios.get(`https://jsonplaceholder.typicode.com/users`)
      .then(res => {
        const persons = res.data;
        this.setState({ persons });
      })
  }

  render() {
    return (
      <ul>
        { this.state.persons.map(person => <li>{person.name}</li>)}
      </ul>
    )
  }
}
```

When dispatching actions to the redux store each action triggers several reducers which change the application state. When calling a RESTful backend these reducers would have to call the backend and wait for the response. But doing an http call is a side effect and thus violates the requirement that the reducers have to be pure functions (https://en.wikipedia.org/wiki/Pure_function). We could call the backend when creating the action and dispatch different actions depending on the outcome of the call (success or fail). Luckily we can use a library that does it for us. With the help of axios – a promised based http client – we can concentrate on creating the request action and the reducers that deal with the respective outcome. Axios offers a redux middleware that handles the execution of the request based on a request action and automatically dispatches success or fail actions. In our first example we search for leads with a search term and save the results in the redux store. First of all we create the axios client and register the axios middleware in the store.