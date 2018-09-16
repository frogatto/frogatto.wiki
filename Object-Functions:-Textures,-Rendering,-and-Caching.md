###### Creating Textures
* `get_texture(filename.png)` — Load a texture from a .png file. Returns a `texture` object.



###### Rendering to Textures
* `…` — …



###### Caching
* `create_cache(int n)` — Returns a new cache with `n` slots.
* `global_cache(constant int n)` — Static function which creates a singleton cache at the point it's called. This is a shortcut for creating a property initialized to the results of `create_cache(n)` and using it. For example:

```python
texture_cache: { type: "object", init: "create_cache(1)" },
my_texture: "texture_object :: query_cache(texture_cache, null, generated_texture)",
```

is equivalent to

```python
my_texture: "texture_object :: query_cache(global_cache(1), null, generated_texture)",
```

* `query_cache(cache cache, any index, any value)` — If `cache`[`index`] has not been populated, populate it with `value`. Return the `value` at `cache`[`index`]. This means a cache with an index of null always returns the same thing. Cache can also be complex data, such as a list of parameters. Note: `cache` and `query_cache` are actually useless with `get_texture`, since `get_texture` already caches internally. See [[Caching Expressions]] for more details and examples on non-texture use.


###### Textures
Each texture, as created by (for example) `get_texture()`, has the following properties.
* `save(filename.png)` — Write the texture as a .png to the user preferences directory. (Where preferences and saved games are.) eg., `my_texture.save('step_1.png')`.
```