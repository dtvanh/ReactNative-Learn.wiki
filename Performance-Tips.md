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
function UsersList() { 
  return ( 
    <View> 
  	  {this.state.users.map((user, i) => <User {...user} key={i} />)} 
    </View> 
  ); 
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

Get rid of ListView component and use FlatList/SectionList/VirtualizedList instead. Every legacy react native app probably has a section where the ListView component is used. When scrolling down a long list, the memory footprint increases linearly and eventually exhausts all available memory. On a device as memory-constrained as a mobile device, this behavior can be a deal breaker for many. Right now React Native have better ScrollView implementations which I can call "Memory-Minded Lists". Changing your ListViews to FlatList can improve your app performance and will reduce memory usage.

## Use Native Navigation

Navigation is a skeleton of the app, so you need to pay much attention to it in order to have a good performance.

**JS based navigation:** There's a limit to how well you can fake navigation with pure JS and small details like side swipe for back get lost, tab navigation, push/pop etc.. Also consider what happens if Apple decides to revamp the design of the navigation bar like they did between iOS 6 and 7. Will we really go to the length of providing two separate experiences for different OS versions with the pure JS implementation? JS based solution is also bad for performance. Navigating between one screen to another may update third screen for no reason if you design a little bit wrong structure.    

**Native Navigation:** As in the web react-native uses one root view by default (RCTRootView on iOS and View on Android) from which view hierarchy of the react-native application starts. But with native navigation system every screen uses separate Root view. This means that instead of a single RCTRootView, app will have several ones running in parallel. Running screens in parallel gives us better performance. Additionally, native navigation approach is much more conservative in terms of memory usage compared to JS based navigation.

## Use "useNativeDriver" for animations where possible

## Do not place all bets on JS

