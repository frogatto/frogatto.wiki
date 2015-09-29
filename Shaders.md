This page documents the Frogatto team's rather tenuous grasp of the Anura engine's shaders.

##Introduction
Shaders in Anura are written with the GLSL (OpenGL Shading Language), not FFL. (However, values can be passed to a shader by setting keys of `uniform_commands`. See the section titled **Passing Values** for details.) A shader is made of two parts, a vertex shader and a fragment shader. Roughly speaking, the first deals with shape, the other with colour.

There are two types of shaders, global shaders and object shaders. Global shaders apply to entire z-orders, while object shaders apply only to their specific object. Due to their more limited scope, object shaders are much faster than global shaders. Object shaders are also easier to organize over a large project.

##Object Shaders
To give an object a shader, set the object's `shader` field to a FSON object with the keys `name`, `vertex`, and `fragment`. For example, a do-nothing shader definition from _shader_example_minimal.cfg_:

	shader: {
		name: "do_nothing",
		vertex: "
			uniform mat4 u_anura_mvp_matrix;
			attribute vec4 a_anura_vertex;
			attribute vec2 a_anura_texcoord;
			varying vec2 v_texcoord;
			void main() {
				gl_Position = u_anura_mvp_matrix * a_anura_vertex;
				v_texcoord = a_anura_texcoord;
			}
		",

		fragment: "
			uniform sampler2D u_tex_map;
			varying vec2 v_texcoord;
			void main() {
				gl_FragColor = texture2D(u_tex_map, v_texcoord);
			}
		",
	},

_shader_example_colour.cfg_ demonstrates a fragment shader which changes the colour of an object, turning it red:

		fragment: "
			uniform sampler2D u_tex_map;
			varying vec2 v_texcoord;
			void main() {
				vec4 pixel_colour = texture2D(u_tex_map, v_texcoord); //[r,g,b,a], 0..1
				
				pixel_colour[1] = 0.0; //Set the blue and green channels to 0, leaving only red and alpha to show.
				pixel_colour[2] = 0.0;
				
				gl_FragColor = pixel_colour;
			}
		",

_shader_example_distort.cfg_ demonstrates a vertex shader which doubles the height of an object:

		vertex: "
			uniform mat4 u_anura_mvp_matrix;
			attribute vec4 a_anura_vertex;
			attribute vec2 a_anura_texcoord;
			varying vec2 v_texcoord;
			void main() {
				vec4 vertex_distorted = a_anura_vertex;
				
				vertex_distorted[1] *= 2; //Scale up by 2 in the y axis.
				
				gl_Position = u_anura_mvp_matrix * vertex_distorted;
				v_texcoord = a_anura_texcoord;
			}
		",

_shader_example_data.cfg_ demonstrates how to pass data from FFL to a shader. When you click on the object, it changes colour. Custom shader uniforms, for example `uniform float colour_multiplier`, can be changed in FFL by setting `shader.uniform_commands.colour_multiplier`.

An example of a real object shader used in-game can be found in the _foliage.cfg_ prototype. This shader has a vertex shader that makes the object shake as if it were in a breeze, and a fragment shader to do [[Palette Shifting]].

##Global Shaders
These shaders are defined in _shaders.cfg_. For example, the `wind_distort` shader is driven by _wind_distortion_controller.cfg_.

If nothing is drawn on the zorders a global shader is active on, the shader will not be run.

##Passing Values
Some data, such as the current cycle, is passed in automatically to a shader. For example, `u_anura_cycle` is a uniform floating point value which matches FFL's decimal value `cycle`. _foilage.cfg_ might be a good place to see some of these. For an example of data being passed from FFL to a shader, look at how the `wind_distort` global shader is driven by _wind_distortion_controller.cfg_.
You can set a shader's uniform values by setting it's key in the `shader.uniform_commands` map. For a simple example of this, check out _shader_example_data.cfg_.