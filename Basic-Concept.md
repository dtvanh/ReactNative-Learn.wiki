# Basic Concepts

## Table of Contents

  1. [How React Native works?](#how-react-native-works)
  1. [The 3 Parts?](#the-3-parts)
  
  
  
## How React Native works?
React Native is fast by default, but it’s so easy to make it slower, especially on Android.

In my practice, I didn't see any JS developer who understands what's going on under the hood, so this article probably should help you to understand how to build react native application that is fast and optimize the performance of the existing ones.

![](https://static1.squarespace.com/static/58d20c79725e25b221549193/t/5936ac375016e1e8535ce662/1496755278242/?format=750w)

1. When the app starts up, the main thread starts execution and start loading JS.

1. When JavaScript code has been loaded main thread sends it to another thread(JS Thread) to keep main thread response which is responsible for the UI. Having a separate thread for JavaScript is a good idea, because when JS does some heavy calculations freezing the thread for a while , the UI thread will not suffer.

1. When React start rendering Reconciler starts "diffing", and when it generates a new virtual DOM(layout) it sends changes to another thread(Shadow thread).

1. Shadow thread ("shadow" because it generates shadow nodes) calculates layout and then sends layout parameters/objects to the main(UI) thread

1. Since only the main thread is able to render something on the screen, shadow thread should send generated layout to the main thread, and only then UI renders. 

  
  
## The 3 Parts

Generally speaking, we can separate React Native to 3 parts

1. React Native - Native side
1. React Native - JS side
1. React Native - Bridge



Here lies one of the main keys to understanding React Native performance. Each side by itself is blazingly fast. The performance bottleneck often occurs when we move from the one realm to the other too much. In order to design a performant React Native app, you must keep passes over the bridge to a minimum.