# The magical world of Webgl🔮
In this article I'm going to let you meet Webgl, the coolest thing on the web (that's a fact).
We're going to look at it's basics and even write some code. So let's dive🤿 in!

## What is Webgl? 
[MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API) says: 

**"WebGL (Web Graphics Library) is a JavaScript API for rendering high-performance interactive 3D and 2D graphics within any compatible web browser without the use of plug-ins."**

That's pretty straight forward. So if you've ever wondered, how did they make this incredible 3d interactive graphic? The answer is probably: **WEBGL**

## Okay cool, but how does it work? 
Let's hear what [MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API) has to say again: 

**"WebGL does so by introducing an API that closely conforms to OpenGL ES 2.0 that can be used in HTML5 [<canvas>](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/canvas) elements."**

So WebGl can draw 2d and 3d graphics on a canvas element. This means that Webgl can't render 'physical' DOM-elements. I hear you thinking: isn't WebGL super heavy in performance? Well it kinda is, but it makes use of the Graphic Processing Unit (GPU) in your device. This is what makes it really fast. 
When WebGl is drawing something to the canvas it makes use of vertices. Vertices are basically points on the screen. By telling WebGl between what points (vertices) it has to draw lines, it can render graphics to the canvas.
WebGl is able to draw graphics to a canvas element by making use of something called shaders. A shader is a program that takes certain information about the vertices making up shape and render that shape to the canvas. 

## Shaders 
Shaders are an essential part of Webgl, because it gives WebGl the power to render to the canvas. Super cool right?! Let's learn to write them. 

Yeah, well... 

**Shaders are hard**. They're not written in Javascript, but in another language called **GLSL**. This language is the reason that WebGl works on the GPU. WebGl makes use of two different types of shaders, Vertex shaders and Fragment shaders. **Vertex shaders** basically position the vertices in the right place. And **Fragment shaders** determine the color of each pixel when the Vertex shader has done its job. Together the Vertex- and the Fragment shaders make the shader program.  




