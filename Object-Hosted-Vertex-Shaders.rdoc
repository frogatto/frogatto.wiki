[22:47:59]  <Jetrel>	Sirp:  I'm trying to make sense of /frogatto/data/object_prototypes/foliage.cfg  since that's what I imagine I'd be imitating to do this custom_object replacement
[22:48:33]  <Sirp>	Jetrel: what tech is it that we're replacing it with exactly?
[22:49:10]  <Jetrel>	Sirp:  I expect you know better than me:  https://github.com/frogatto/frogatto/blob/master/data/object_prototypes/foliage.cfg
[22:49:59]  <Jetrel>	Sirp:  there are some nice utility functions I wrote in this object:  https://github.com/frogatto/frogatto/blob/master/data/objects/props-interactive/obstacles/fungus_bracket_springy.cfg
[22:50:36]  <Jetrel>	Sirp:  essentially I can use them to convert any and all current custom_draw commands into a [-1, 1] normalized cartesian space
[22:51:25]  <Jetrel>	Basically the resulting data structure is:  [[[decimal, decimal], [decimal,decimal]]]
[22:51:44]  <Jetrel>	Where these are:  [[x, y], [u,v]] pairs
[22:52:02]  <Jetrel>	That's what I'd like to have a shader command that can work with.
[22:52:40]  <Sirp>	Jetrel: okay just checking
[22:53:07]  <Jetrel>	I'd like to write something nice and generic that can take a list of arbitrary length like that, and just do a plain old uv mapping of our un-warped sprite, to a final warped blit.
[22:53:27]  <Sirp>	I thought we already replaced the foliage with my new approach? We didn't do that?
[22:53:56]  <Jetrel>	We did, and I don't know how to get from there to here.
[22:54:25]  <Jetrel>	There's a lot of stuff inside the shader: {} block I don't understand.
[22:56:26]  <Sirp>	Jetrel: so sorry, to be clear here what we want to do is take the stuff in foliage.cfg and replicate it into other objects that use custom_draw ?
[22:56:30]  <Sirp>	so we can eliminate custom_draw ?
[22:56:40]  <Jetrel>	Sirp:  yes, more or less.
[22:57:18]  <Jetrel>	Sirp:  but we need to ease me into understanding this, because all I 'grok' is what I did in fungus_bracket_springy.cfg
[22:57:44]  <Jetrel>	I had great difficulty understanding this in the edge-based coordinates. :/
[22:57:47]  <Sirp>	sure.
[22:59:45]  <Jetrel>	so for example, the first big item I don't understand is what the significance of the different variables declared at the top are.
[23:00:03]  <Jetrel>	besides perhaps "u_anura_cycle"
[23:03:10]  <Sirp>	Jetrel: okay so firstly let's have an overview
[23:03:16]  <Sirp>	in vertex: " ... " we have a *vertex shader*
[23:04:54]  <Sirp>	a vertex shader's job is to determine the xy and uv points.
[23:05:14]  <Sirp>	so it wants to output to gl_Position the xy point at which drawing will take place
[23:05:33]  <Sirp>	and it wants to output to v_texcoord the uv point on the texture at which drawing will take place
[23:05:46]  <Sirp>	so those are its outputs -- gl_Position is the xy output and v_texcoord is the uv output
[23:06:08]  <Jetrel>	okay
[23:06:32] DDR	takes notes
[23:06:33]  <Sirp>	u_anura_mvp_matrix is just the OpenGL transformation matrix that is currently applied. It should be multiplied through at the end if we want to honor OpenGL transforms (which we do)
[23:07:00]  <Sirp>	a_anura_vertex is the *input* xy position
[23:07:14]  <Sirp>	a_anura_texcoord is the *input* uv position
[23:08:05]  <Sirp>	so a "trivial" shader would just do a straightthrough gl_Position = a_anura_vertex*u_anura_mvp_matrix; v_texcoord = a_anura_texcoord;
[23:08:08]  <Sirp>	and be done
[23:08:39]  <Sirp>	in this shader you'll see we DO do a 'straightthrough' of the uv co-ordinates. We don't touch them. We play with the xy co-ordinates though
[23:09:06]  <Jetrel>	Okay, that makes sense.
[23:09:52]  <Sirp>	Jetrel: so the last two inputs are u_anura_sprite_area and u_anura_draw_area
[23:10:01]  <Sirp>	these are each rectangles (NB: vec4)
[23:10:23]  <Jetrel>	What's up with the "vec" there?
[23:10:26]  <Sirp>	Jetrel: they give you the *context* of where your xy and uv co-ordinates are.
[23:10:38]  <Sirp>	Jetrel: vec4 just means a [float,float,float,float]
[23:11:10]  <Jetrel>	okay...  xywh?  xyx2y2?
[23:11:20]  <Sirp>	xyx2y2
[23:11:29]  <Sirp>	so you'll notice some parameters are uniforms
[23:11:32]  <Sirp>	some are attributes
[23:11:46]  <Sirp>	remember this vertex shader is being run in parallel on all the vertices at once
[23:11:58]  <Sirp>	a *uniform* is a value that is the same for every vertex in an object
[23:12:08]  <Sirp>	an *attribute* is a value that is different for every vertex
[23:12:35]  <Jetrel>	hmmm
[23:12:37]  <Jetrel>	uh
[23:12:54]  <Jetrel>	Sirp:  we're placing these types on values that are already, inherently, of that nature?
[23:12:58]  <Jetrel>	i.e.
[23:13:27]  <Sirp>	so when drawing a foliage object, all of the vertices get told the same u_anura_draw_area -- this is the rectangle encompassing all the vertexes being drawn
[23:13:39]  <Jetrel>	"attribute vec4 a_anura_vertex is the *input* xy position" ->  this varies because just by definition, if we have several different vertices at different positions, those are different numbers?
[23:13:52]  <Jetrel>	So that's "why" we make it an attribute, yes?
[23:15:07]  <Sirp>	Right. Basically these are inputs that Anura allows you to declare in your shader. Anura looks for a uniform called u_anura_sprite_area and populates it if it exists in the shader.
[23:15:29]  <Sirp>	likewise, it looks for an attribute, a_anura_vertex and populates it if it exists in the shader.
[23:15:34]  <Jetrel>	uhm
[23:15:44]  <Jetrel>	Yeah, the predicate of those last two sentences has me lost
[23:15:57]  <Sirp>	what do you mean?
[23:16:31]  <Jetrel>	hmmm
[23:17:15]  <Sirp>	basically this shader is a nice little reference on the input values Anura recognizes in a shader. You can copy them for other shaders.
[23:17:22]  <Jetrel>	Anura looks for a uniform called u_anura_sprite_area and populates it if it exists in the shader. ->  "so, by declaring attribute vec4 a_anura_vertex; on line 14, this means that when Anura tries to parse the shader declared between lines 18 and 56, it will use this as the declaration for that value.
[23:17:28]  <Sirp>	you can also declare inputs with different names, and pass them in using FFL
[23:17:58]  <Sirp>	Jetrel: no not quite.
[23:18:08]  <Sirp>	Jetrel: what I mean is this...
[23:18:19]  <Sirp>	everything inside vertex: " ... " is nothing Anura parses directly
[23:18:25]  <Jetrel>	...  however, I can't figure out where it originally gets those values from - are all of these declarations things that match up with engine builtin values provided to every shader when it runs?
[23:18:31]  <Sirp>	it takes the entire string and gives it to the OpenGL GLSL implementation
[23:18:43]  <Sirp>	Jetrel: right, exactly
[23:19:11]  <Sirp>	Jetrel: so what happens is it takes this entire string and tells OpenGL to build a shader out of it
[23:19:48]  <Jetrel>	Sirp:  right, so within our GLSL implementation, we have "special meanings" for those strings?
[23:19:51]  <Sirp>	then it queries the shader object OpenGL has. It says "Do you by chance have a uniform u_anura_sprite_area? It should be a vec4. It is? Okay great I'm going to populate it with the sprite area value I have."
[23:19:55]  <Sirp>	Jetrel: exactly
[23:20:06]  <Sirp>	anything with _anura_ in the name is an "Anura builtin"
[23:20:14]  <Jetrel>	Okay, wonderful.  That makes sense. :)
[23:20:29]  <Sirp>	then if you want you can make your own shader parameters and use FFL to pass
[23:20:46]  <Jetrel>	Sirp:  so other than those builtins (and the business you're about to describe) we have no access to our surrounding object.
[23:20:46]  <Sirp>	we have examples in Argentum Age which do this.
[23:20:56]  <Sirp>	Jetrel: correct.
[23:21:02]  <Jetrel>	Great.
[23:21:10]  <Sirp>	anything you want the shader to know about you have to pass in either the Anura builtins or by using FFL to do it.
[23:21:43]  <Sirp>	Jetrel: also note that to set all this up, you set an object's uv_segments using FFL to give it the desired number of vertices.
[23:22:11]  <Jetrel>	So really on those variable declarations - you're *not* making up new variables, you're instead providing a list of existing builtins you want to opt into.
[23:22:29]  <Sirp>	Jetrel: right, exactly.
[23:22:35]  <Jetrel>	Okay, good, that makes sense.
[23:34:27]  <Jetrel>	so besides the foliage, we've got 15 objects which use custom_draw.  Of these, some 10 or so are just cheap "perspective tricks".
[23:34:48]  <Jetrel>	(done to give a 2d object an illusion of being a slightly 3d object)
[23:36:03]  <Jetrel>	Those ought to be reasonably easy to convert - after that, though, there's a much more complex set of 5-6 objects that do some fairly involved things.
[23:36:17]  <Sirp>	Jetrel: note that if you are just doing it *once* you can use xy_array and uv_array. I would caution against editing this from FFL every frame though.