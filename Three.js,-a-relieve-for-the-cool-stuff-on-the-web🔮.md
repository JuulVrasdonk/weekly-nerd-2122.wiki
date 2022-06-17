# Three.js, a relieve for the cool stuff on the web🔮
In this article I'm going to let you meet Webgl, the coolest thing on the web (that's a fact).
We're going to look at it's basics. So let's dive🤿 in!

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

Here is an example of GLSL:

```GLSL
const vsSource = `
    attribute vec4 aVertexPosition;

    uniform mat4 uModelViewMatrix;
    uniform mat4 uProjectionMatrix;

    void main() {
      gl_Position = uProjectionMatrix * uModelViewMatrix * aVertexPosition;
    }
  `;
```

## A (better) alternative 
To do anything useful with WebGL you need to know how to write shaders. That sucks. But there is an alternative: Three.js. Three.js is a library build on WebGL. Three.js makes it a lot easier to draw a graphic on the canvas. You want prove? 

This is the WebGL way: 

First we create the Vertex and Fragment shaders.

Vertex shader: 

```GLSL
const vsSource = `
    attribute vec4 aVertexPosition;

    uniform mat4 uModelViewMatrix;
    uniform mat4 uProjectionMatrix;

    void main() {
      gl_Position = uProjectionMatrix * uModelViewMatrix * aVertexPosition;
    }
  `;
```

Fragment shader: 

```GLSL
  const fsSource = `
    void main() {
      gl_FragColor = vec4(1.0, 1.0, 1.0, 1.0);
    }
  `;
```

Initializing the shaders:

```JS
function initShaderProgram(gl, vsSource, fsSource) {
  const vertexShader = loadShader(gl, gl.VERTEX_SHADER, vsSource);
  const fragmentShader = loadShader(gl, gl.FRAGMENT_SHADER, fsSource);

  const shaderProgram = gl.createProgram();
  gl.attachShader(shaderProgram, vertexShader);
  gl.attachShader(shaderProgram, fragmentShader);
  gl.linkProgram(shaderProgram);

  if (!gl.getProgramParameter(shaderProgram, gl.LINK_STATUS)) {
    alert('Unable to initialize the shader program: ' + gl.getProgramInfoLog(shaderProgram));
    return null;
  }

  return shaderProgram;
}

function loadShader(gl, type, source) {
  const shader = gl.createShader(type);


  gl.shaderSource(shader, source);

  gl.compileShader(shader);

  if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
    alert('An error occurred compiling the shaders: ' + gl.getShaderInfoLog(shader));
    gl.deleteShader(shader);
    return null;
  }

  return shader;
}
```

``` JS
function initBuffers(gl) {

  const positionBuffer = gl.createBuffer();

  gl.bindBuffer(gl.ARRAY_BUFFER, positionBuffer);

  const positions = [
     1.0,  1.0,
    -1.0,  1.0,
     1.0, -1.0,
    -1.0, -1.0,
  ];

  gl.bufferData(gl.ARRAY_BUFFER,
                new Float32Array(positions),
                gl.STATIC_DRAW);

  return {
    position: positionBuffer,
  };
}
```

**Congratulations you drew this square!**
![just a square](https://github.com/JuulVrasdonk/weekly-nerd-2122/blob/master/square.png)

Now let's do it the Three.js way

Install Three:

```node
npm i three
```

Create a scene: 

```JS
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera( 75, window.innerWidth / window.innerHeight, 0.1, 1000 );

const renderer = new THREE.WebGLRenderer();
renderer.setSize( window.innerWidth, window.innerHeight );
document.body.appendChild( renderer.domElement );
```

Create the shape:

```JS
const geometry = new THREE.BoxGeometry( 1, 1, 1 );
const material = new THREE.MeshBasicMaterial( { color: 0x00ff00 } );
const cube = new THREE.Mesh( geometry, material );
scene.add( cube );

camera.position.z = 5;
``` 

Render the scene: 

```JS
function animate() {
	requestAnimationFrame( animate );
	renderer.render( scene, camera );
}
animate();
```

**That's it!**
The animate function at the end also made it super easy to animate the cube. 

I hope you understand the true power of Three.js now. WebGL is an insane web api. But it's way to hard to use. Three.js is our middleman in this situation. Our best friend.🙂

## Sources: 

### Theory: 
[MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/)
[Threejs-journey](https://threejs-journey.com)

### Code
[Three.js](https://threejs.org/docs/index.html#manual/en/introduction/Creating-a-scene)
[MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Tutorial/Adding_2D_content_to_a_WebGL_context)