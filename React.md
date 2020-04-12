[React](https://reactjs.org)

JSX:

class HelloEverest extends React.Component {

 constructor(props) {
    super(props);
    this.state = { key:value };
  }

  componentDidMount() {
  }

  componentWillUnmount() {
  }

  render() {
    return (
      <div>
        Hello {this.props.name}
      </div>
    );
  }
}

ReactDOM.render(
  <HelloMessage name="Taylor" />,
  document.getElementById('hello-example')
);