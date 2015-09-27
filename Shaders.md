This page documents the Frogatto team's rather tenuous grasp of the Anura engine's OpenGL Shaders.

##Introduction
There are two main types of shaders in Anura - global shaders, and object shaders. Either shader is composed of two parts - a vertex shader and a fragment shader. However, global shaders apply to entire z-orders, while object shaders apply only to their specific object. Due to their more limited scope, object shaders are much faster than global shaders. Object shaders are also easier to organize over a large project.

Shaders are written with the GLSL (OpenGL Shading Language), not FFL. Values can be passed to a shader by setting keys of `uniform_commands`. See the section titled **Passing Values** for details.

##Object Shaders
An example of an object shader can be found in _foliage.cfg_.

##Global Shaders
These shaders are defined in _shaders.cfg_. For example, the `wind_distort` shader is driven by _wind_distortion_controller.cfg_.

##Passing Values
Some data, such as the current cycle, is passed in automatically to a shader. For example, `u_anura_cycle` is a uniform floating point value which matches FFL's decimal value `cycle`. _foilage.cfg_ might be a good place to see some of these. For an example of data being passed from FFL to a shader, look at how the `wind_distort` global shader is driven by _wind_distortion_controller.cfg_.