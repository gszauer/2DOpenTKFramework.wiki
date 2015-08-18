#TextureManager
The texture manager has 3 important roles: to load, draw and unload textures. 

* **Loading a texture**: Returns a reference counted handle to a texture. If you load the same texture two times it is only loaded into memory once. It will not be unloaded from memory until you unload it twice.
* **Drawing a texture**: Draws a texture using hardware acceleration. Several transformation like translate, rotate and scale can be applied to what is being drawn with the right arguments. This function has a LOT of overloads.
* **Unloading a texture**: Removes one from the reference count of the given texture. Once the reference count reaches 0 the textures memory is eligable to be released.

You are responsible for managing loaded textures, this means every time you load a texture you must unload it! Always unload a loaded texture using ```UnloadTexture```.

Textures are reference counted. Don't share a reference you obtained trough ```LoadTexture```, more on this later.

// TODO: Talk about POT textures

Let's explore how to actually use the texture manager. We are going to be starting from [the skeleton](https://github.com/gszauer/2DOpenTKFramework) created on the repository's front page.

#Initialize and shutdown 
The texture manager's Initialize and shutdown functions have the same signature as the ```GraphicsManager```'s initialize and shutdown. The texture manager is unique in that it requires the GraphicsManager to be initialized first. When initializing and shutting down multiple managers, always shut down in the reverse order that you intialized. To intialize and shutdown the ```TextureManager``` in **Program.cs**

```
public static void Initialize(object sender, EventArgs e) {
    GraphicsManager.Instance.Initialize(Window);
    TextureManager.Instance.Initialize(Window);
}

public static void Update(object sender, FrameEventArgs e) {
    // UPDATE GAME
}

public static void Render(object sender, FrameEventArgs e) {
    // RENDER GAME
}

public static void Shutdown(object sender, EventArgs e) {
    TextureManager.Instance.Shutdown();
    GraphicsManager.Instance.Shutdown();
}
```

#Load and unload
[Download this]() texture pack. Unzip into an ```Assets``` folder next to the visual studio solution (sln) file. Make sure to set the working directory in project settings.

We can load a texture using the ```LoadTexture``` member function of the ```TextureManager``` class. The signature of this function:

```
public int LoadTexture(string texturePath)
```

The function returns an integer. This is a handle to the texture you just loaded. You need to hang on to this integer as it will be used to draw and later unload the texture. We're going to load 3 textures in this demo, so let's create three static variables in **Program.cs**

```
static int texBird = -1;
static int texJack = -1;
static int texAku = -1;
```

These are going to be the handles to our textures. They don't HAVE to be -1 by default, but using a known value makes it easy to debug (And loaded handles will always be >= 0). Now, let's load up these textures in the ```Initialize``` method of **Program.cs**

```
public static void Initialize(object sender, EventArgs e) {
    GraphicsManager.Instance.Initialize(Window);
    TextureManager.Instance.Initialize(Window);

    texBird = TextureManager.Instance.LoadTexture("Assets/Bird.png");
    texJack = TextureManager.Instance.LoadTexture("Assets/Jack.png");
    texAku = TextureManager.Instance.LoadTexture("Assets/Aku.png");
}
```

Get in the habit of unloading whatever you loaded as soon as you load it. To unload a texture just pass it's handle to the ```Unload``` method of the ```TextureManager```, the signature of this method looks like this:

```
public void UnloadTexture(int textureId)
```

In that spirit, let's unload these images in the ```Shutdown``` function of **Program.cs**

```
public static void Shutdown(object sender, EventArgs e) {
    TextureManager.Instance.UnloadTexture(texBird);
    TextureManager.Instance.UnloadTexture(texJack);
    TextureManager.Instance.UnloadTexture(texAku);

    // You don't HAVE to set these to -1, but it will make debugging
    // a lot easyer if you set freed references to a known value
    texBird = texJack = texAku = -1;

    TextureManager.Instance.Shutdown();
    GraphicsManager.Instance.Shutdown();
}
```

Take note that we loaded the textures after the managers where initialized, so we delete the textures before they are shut down. This makes sense, after all you need a manager to unload the texture. In the next section we will explore how to draw these textures

#Draw texture

All texture rendering must be done between ```ClearScreen``` and ```SwapBuffers```, let's get the render function ready:

```
public static void Render(object sender, FrameEventArgs e) {
    GraphicsManager.Instance.ClearScreen(Color.CadetBlue);

    // TODO: Draw textures

    GraphicsManager.Instance.SwapBuffers();
}
```

You can draw a texture using the ```Draw``` method of the ```TextureManager```. This can get a bit tricky, the Draw method has several overloads. We're going to go over them one at a time.

The first overload we are going to go over is the simplest, it's signature looks like this:

```
public void Draw(int textureId, Point screenPosition)
```

This method will take a texture ID, and draw the entire texture at a given screen position.

* Use the above function to draw **texAku** at point 0, 0

Assuming your game window is 800 x 600 your screen should look like this:

![AKU](https://dl.dropboxusercontent.com/u/48598159/aku_sample.png)

The aku texture is 1024 x 1024. If you re-size the window you can see that it doesn't really fill the entire window, it just fit in the default resolution perfectly. Each overload is going to add more and more arguments to the function. But the first few arguments are always going to be the same. Let's explore the next overload.

The next overload will let us scale the image on screen. The Bird texutre is 512 x 512, let's draw it in several different resolutions. The signature for scaling looks like:

```
public void Draw(int textureId, Point screenPosition, float scale)
public void Draw(int textureId, Point screenPosition, PointF scale)
```

You can use either overload of the function. The one that takes a single float for scale will scale both width and height uniformly. The one that takes a PointF will let you scale the X and Y axis independently. After aku

* Draw **texBird** at 0, 0 with a uniform scale of 0.25
* Draw **texBird** at 50, 0 with a uniform scale of 0.5
* Draw **texBird** at 170, 30 with a uniform scale of 0.75

Your screen should look like this:

![Bird](https://dl.dropboxusercontent.com/u/48598159/bird_sample.PNG)

We drew the bird texture 3 times, but it's only loaded into memory once! So far every time we've drawn a texture it's been the whole texture. But sometimes you only want to draw a part of a texture. The next overload we look at will allow us to do just this! If you look at Jack.png you will notice Jack is in the bottom of the image with the top being filled with trash, let's draw only the useful sub-image.

The signature for this function looks like this:

```
public void Draw(int textureId, Point screenPosition, float scale, Rectangle sourceSection)
public void Draw(int textureId, Point screenPosition, PointF scale,  Rectangle sourceSection) 
```

We have two rectangles because every new render functionality is just an extra paramater. When we introduced scaling we added an override, and that override must be respected here too. The sourceSection Rectangle argument is in pixels the sub-section of the texture we want to draw. We will draw only what is inside of the sourceSection rectangle to screen. After the birds

* Draw **texJack** at 0, 288 with a uniform scale of 1 using the following source rect:
  * X: 0, Y: 200, W: 256, H: 312
      * H is 312 because Y starts at 200, and total height is 512. 512 - 200 = 312

#Rotation

#Multiple references

#Getting width & height

#On your own
Delete the texture code we have added so far. 

TODO: FS LAB

#Room for improvement
Right now the TextureManager does not batch draw calls, instead it uses what is known as immediate rendering. In immediate rendering when a Draw call is made the texture is drawn right away. Batching means to draw everything that shares the same texture in one draw call. This is achieved by building up a queue of items to draw, then sorting the queue based on texture handles.

Batching can reduce the number of draw calls being made by up to 90%. This is not an action item for you, just something to be aware of. If your applications performance starts to suffer (IE, you can't keep a solid 60 FPS) let me know and we can implement batching. 

Implementing batching involves rewriting the entire Draw fnction of the TextureManager and adding some extra function calls. Initially it's being left out to keep the render code simple.