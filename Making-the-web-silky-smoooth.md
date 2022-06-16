# Making the web silky smoooth🫧
First, what do we consider **silky smoooth animations** on the web? Well it's actually very simple.
Web animations are considered smooth when they're executed at a frame rate of 60 frames per second (or more).
The second question that probably comes to mind is: How do I achieve this frame rate? Well... This answer is somewhat more 
complicated. It basically comes down to a lot of optimisation work. Super fun🙃.

## Basic theory: Main thread
Before we start talking about optimisation, we need to take a look at the main thread.
Okay... But what is it? Let's look at [MDN](https://developer.mozilla.org/en-US/docs/Glossary/Main_thread).

**"The main thread is where a browser processes user events and paints. By default, 
the browser uses a single thread to run all the JavaScript in your page, 
as well as to perform layout, reflows, and garbage collection. 
This means that long-running JavaScript functions can block the thread, 
leading to an unresponsive page and a bad user experience."**

😵‍💫🤯

Let me explain it in more human way. 
Imagine a line of people waiting for checkout in a grocery store. This line is the main thread. 
One person in line may have more groceries than the other and will therefor take longer to check out. 
The same goes for the main thread. One Javascript function, for example, will take a longer time to process. 
Which eventually causes [jank](https://developer.mozilla.org/en-US/docs/Glossary/Jank), frame drops.  
So, if you want smoooth animations => make sure the main thread is your friend. 

<img src="https://images.unsplash.com/photo-1520894554740-b5e06c0e0ce4?ixlib=rb-1.2.1&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=2274&q=80"
     alt="people waiting in line"
     width= "500px" />

## Another basic theory: the rendering waterfall
[MDN about the rendering waterfall](https://developer.mozilla.org/en-US/docs/Web/Performance/Animation_performance_and_frame_rate#the_rendering_waterfall): 
The process a browser uses to paint changes to a page when an element is animating CSS properties can be described as a waterfall consisting of the following steps:

<img src="https://developer.mozilla.org/en-US/docs/Web/Performance/Animation_performance_and_frame_rate/css-rendering-waterfall.png"
     alt="people waiting in line"
     width= "1000px" />

1. **Recalculate Style**: when a property for an element changes, the browser must recalculate computed styles.
2. **Layout**: next, the browser uses the computed styles to figure out the position and geometry for the elements. This operation is labeled "layout" but is also sometimes called "reflow".
3. **Paint**: finally, the browser needs to repaint the elements to the screen. One last step is not shown in this sequence: the page may be split into layers, which are painted independently and then combined in a process called "Composition".

### Css property cost
You remember the grocery line example? I hope so.
In the example I told you about people with more groceries than others. And these people would take more time to checkout. 
Well the same happens in CSS-world. Some CSS properties are heavier than others. Which means they will take longer to paint on the screen. If you are interested in the so called 'cost' of different CSS properties, take a look at [this table](https://developer.mozilla.org/en-US/docs/Web/Performance/Animation_performance_and_frame_rate#css_property_cost) The important thing for us is to know the least expensive properties. Which are: opacity and transform. These properties are the way to go when it comes to keeping the 60fps rate on the web. 

## Examples
This means that this: 

```CSS 

.box {
    left: 10px;
    position: absolute;
    transition: .2s;
    &.active {
        left: 0px;
    }
}
```

becomes this: 
```CSS
.box {
    transform: translateX(10px);
    position: absolute;
    transition: .2s;
    &.active {
        transform: translateX(0px);
    }
}
```






Artikeltje over 60fps animaties. Hoe maak je ze? Wat zijn de nadelen? Progressive enhancement? 




https://www.algolia.com/blog/engineering/performant-web-animations/ (aangeraden door awwwards)
https://developer.mozilla.org/en-US/docs/Web/Performance/Animation_performance_and_frame_rate\
https://medium.com/outsystems-experts/how-to-achieve-60-fps-animations-with-css3-db7b98610108
https://www.sitepoint.com/achieve-60-fps-mobile-animations-with-css3/