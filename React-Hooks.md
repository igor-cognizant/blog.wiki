use state and other React features without writing a class.

Using hooks removes the need for many abstractions like Higher Order Components (HOC) and render props.  
They allow you to add functionality to the application without having to change the component hierarchy and without having to encapsulate components.

```
import React, { useState } from 'react';

function Example() {
  // Declare a new state variable, which we'll call "count"
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```
