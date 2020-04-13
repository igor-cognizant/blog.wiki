[Redux-Saga](https://redux-saga.js.org/)

to make application side effects (i.e. asynchronous things like data fetching.   
saga is like a separate thread in your application that's solely responsible for side effects.  

(redux-thunk ... based on "callback hell")

```
class UserComponent extends React.Component {
  ...
  onSomeButtonClicked() {
    const { userId, dispatch } = this.props
    dispatch({type: 'USER_FETCH_REQUESTED', payload: {userId}})
  }
  ...
}
```
