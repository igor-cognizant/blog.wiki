All React components must act like pure functions with respect to their props.  

“pure” because they do not attempt to change their inputs, and always return the same result for the same inputs.  

```
class Clock extends React.Component {
  constructor(props) {
    super(props);
    this.state = {date: new Date()};
  }
  componentDidMount() {
  }
  componentWillUnmount() {
  }
  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>It is {this.state.date.toLocaleTimeString()}.</h2>
      </div>
    );
  }
}
```

```
my_function() {
    this.setState({
      date: new Date()
    });
  }
```

