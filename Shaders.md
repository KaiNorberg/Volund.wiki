### Creating Shaders

To create a Shader called X, from file path Y the following can be written:

```java
X = Shader:new(Y)
```

To create an instance of the ```Simple.vshader``` called X write the following:


```java
X = Shader:new("Simple.vshader")
```
 
## Included Shaders

Volund has several built-in shaders, which can be distinguished from user-created shaders by their ```.vshader``` extension. The following is a list of all the included shaders and their associated uniforms. Note that these uniforms should be defined in the material, not in the shader itself. For more information, see [Materials](https://github.com/Kaj9296/Volund/wiki/Components) for more info.


### Simple.vshader

The Simple shader uses the Blinn-Phong algorithm to render an object. This method is generally fast, but may not produce the highest quality graphics.

| Uniform Name | Type |
| --- | --- |
| Color  | Vec3  |
| AmbientLighting | Vec3 |

### SimpleTexture.vshader

The SimpleTexture shader uses the Blinn-Phong algorithm to render an object. This method is generally fast, but may not produce the highest quality graphics. It is differentiated from the Simple shader by the fact that it applies a texture to the objects it draws.

| Uniform Name | Type 
| --- | --- |
| ColorTexture | Texture |

## PBR.vshader

The PBR (physically-based rendering) shader is designed to accurately reproduce the appearance of real-world materials in a 3D graphics rendering. It does this by simulating the way that light interacts with different types of materials, taking into account factors such as surface roughness, metalness, and reflectivity. It is generally intended to be used for situations were graphical fidelity is important however it is currently WIP, and not a very high priority.

| Uniform Name | Type 
| --- | --- |
| Albedo | Vec3 |
| Metalness | Float |
| Roughness | Float |


