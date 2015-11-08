# Shading

* World made of object color, vertex colors, lighting
* Avoid textures, but when used keep crisp to mimic vertex coloring.
* generic shaders
  * [Assets/shaders/vertex-shadow.shader](https://github.com/selfsame/procadia/blob/master/Assets/shaders/vertex-shadow.shader)
  * [Assets/shaders/vertex-shadow-diffuse.shader](https://github.com/selfsame/procadia/blob/master/Assets/shaders/vertex-shadow-diffuse.shader)
    * (allows changing instance base color that blends with vertex layer)




![](http://selfsamegames.com/temp/artdesign/1.png)
![](http://selfsamegames.com/temp/artdesign/2.png)
![](http://selfsamegames.com/temp/artdesign/3.png)
![](http://selfsamegames.com/temp/artdesign/4.png)
![](http://selfsamegames.com/temp/artdesign/5.jpg)
![](http://selfsamegames.com/temp/artdesign/6.png)


# Blender workflow:

## organic modeling

![](http://selfsamegames.com/temp/artdesign/organic.png)

* high poly sculpt is decimated to appropriate poly count

* Shading set to smooth

* EdgeSplit modifier used to sharpen some edges

* modifiers applied

### Scale 

* 1 Blender Unit = 1 Meter = .1 Unity Meter

* Either work at 10x scale in blender or Set the scale factor in Unity's Import Settings to 10

* **Apply scale and rotation in blender with ```CTRL-A``` (Very important for procedural base meshes!)**

## materials

* Materials are merged in unity by their name, give your materials unique names!

* Keep materials simple, if you need more than a few solid colors consider using vertex colors.

* When using vertex colors use a material called ```VERTEX```

![](http://selfsamegames.com/temp/artdesign/material.png)

## exporting

* use .fbx format

* each .fbx should be one object, makes updating meshes used by unity prefabs a safe thing

![](http://selfsamegames.com/temp/artdesign/fbx.png)

![](http://selfsamegames.com/temp/artdesign/res.png)

