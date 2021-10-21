# OpenGLRenderer and Shaders

The Opengl rendering pipeline in manim involves logic in both python code and programs called [shaders](https://en.wikipedia.org/wiki/Shader). Shaders are programs designed to run on graphics cards. They are written in a language called glsl that is similar in syntax to c++. Shaders can be broken into three categories [Vertex Shaders](#Vertex-Shaders), [Geometry Shaders](#Geometry-Shaders) and [Fragment Shaders](#Fragment-Shaders). Generally speaking each `OpenGLMobject` will be assigned to a vertex shader, a fragment shader and optionally a geometry shader. In some cases multiple of a given type of shader can also be used. 

The order of processing is **vertex shader** -> **geometry shader** -> **fragment shader**.

### Assigning Manim Shaders

In this section we will discuss how manim's existing shaders are assigned. There are also options to use [custom shaders](#Using-Custom-Shaders).

Manim's shaders are stored in [manim/renderer/shaders](https://github.com/ManimCommunity/manim/tree/main/manim/renderer/shaders). You will notice that shaders are stored in groups containing at least a vertex shader, a fragment shader and optionally a geometry shader. This makes up the opengl pipeline. In manim we only need to point it to the directory and it will detect the shaders based on the following naming convention:

* Vertex shader -> vert.glsl
* Geometry shader -> geom.glsl
* Fragment shader -> frag.glsl

Manim knows what shader folder to look by class attributes. There are two base classes that are relevant here:

* `OpenGLMobject` uses a single class attribute `shader_folder` to define the shader that should be used. By default no shader is defined, however subclasses that require a shader should set this. An example of a class that defines this attribute is `OpenGLPMobject` as shown below

```py
class OpenGLPMobject(OpenGLMobject):
    shader_folder = "true_dot"
```

* `OpenGLVMobject` uses two groups of shaders, one for stroke and one for fills and so two class attributes can be set to define the shaders that are to be used. These attributes are `stroke_shader_folder` that defaults to `quadratic_bezier_stroke` and `fill_shader_folder` that defaults to `quadratic_bezier_fill`. When extending this class these attributes can be set for subclasses to use different shaders for example the below class will extend `OpenGLVMobject` and set its own shaders

```py
class MyCustomClass(OpenGLVMobject):
    stroke_shader_folder = "vectorized_mobject_stroke"
    fill_shader_folder = "vectorized_mobject_fill"
```

### Passing Data to Shaders

### Using Custom Shaders

### Vertex Shaders

### Geometry Shaders

### Fragment Shaders
