# Tips about Performance

## Table of Contents

  1. [Use shouldComponentUpdate?](#use-shouldcomponentupdate)
  1. [Attach a key associated with your object](#attach-a-key-associated-with-your-object)
  1. [Get rid of ListView](#get-rid-of-listview)
  1. [Use Native Navigation](#use-native-navigation)
  1. [Use "useNativeDriver" for animations where possible](#use-usenativedriver-for-animations-where-possible)
  1. [Do not place all bets on JS](#do-not-place-all-bets-on-js)
  
  
  
  
## Use shouldComponentUpdate?

One of the most common issues is to not implement this lifecycle, diff state and props yourself for the first - see if your component should update or not, don’t pass too much unnecessary work to Reconciler, probably this will drop your JS thread's FPS. Though extend from PureComponent instead of Component.
  
  
## Attach a key associated with your object
	
	```jsx
    // bad
    const Listing = React.createClass({
      // ...
      render() {
        return <div>{this.state.hello}</div>;
      }
    });

    // good
    class Listing extends React.Component {
      // ...
      render() {
        return <div>{this.state.hello}</div>;
      }
    }
    ```
	
	What happens when we sort, for instance, "users" array or add/remove a new user object to the array from the middle?

It will destroy rest User components and will create new components. But is there any need to do that? NO! Reconciler can’t find a way how to reuse existing components and that’s why it recreates many User components. It will send data to shadow thread through RN bridge - yoga will calculate much data again, and will send to UI, and it will render UI. To avoid similar performance issue - think what key are you give to your component? Is it attached to your data or not. So if you’ll give <User /> component user.id as key, it will reuse existing components, and just will move they directions, instead of destroying and creating, this will improve your list performance a lot.

	```jsx
	function UsersList() { 
	  return ( 
		<View> 
		 {this.state.users.map((user, i) => <User {...user} key={user.id} />)} 
		</View> 
	  ); 
	}
	```

## Get rid of ListView

## Use Native Navigation

## Use "useNativeDriver" for animations where possible

## Do not place all bets on JS

