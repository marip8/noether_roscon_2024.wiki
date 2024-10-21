# Exercise 2c

Create a no-op tool path planner that simply does not return any tool paths.
This capability will be useful for more quickly testing mesh modifiers.
Once complete, tune your cylinder extraction mesh modifier while using this no-op tool path planner.
When the tuning is done, put all of the pieces together to produce a camera inspection tool path for this cylindrical component.
The results should look like the images below:

![Initial](https://github.com/marip8/noether_roscon_2024/blob/main/exercises/exercise_2c_1.png)

![Final](https://github.com/marip8/noether_roscon_2024/blob/main/exercises/exercise_2c_2.png)

## Tasks
- Complete the lines marked `TODO` in the [header files](https://github.com/marip8/noether_roscon_2024/blob/main/include/noether_roscon_2024/exercise_2c) and [source files](../src/exercise_2c)
- Uncomment the lines adding this plugin in the [plugin source file](https://github.com/marip8/noether_roscon_2024/blob/main/src/plugins.cpp)
- Uncomment [these lines in the `CMakeLists.txt` file](https://github.com/marip8/noether_roscon_2024/blob/main/CMakeLists.txt#L19-L20) to make sure these new classes get built 
- Compile
- Test by using this tool path planner with the cylinder extraction mesh modifier and camera standoff tool path modifier using [this mesh](https://github.com/marip8/noether_roscon_2024/blob/main/meshes/cylinder.ply)

> Note: Remember to add the name of our plugin library to the environment variable that allows `noether` to find libraries providing plugins:
```
export NOETHER_PLUGIN_LIBS=noether_roscon_2024_plugins
```
