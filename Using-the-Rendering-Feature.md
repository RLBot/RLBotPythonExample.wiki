# Rendering drawings on screen - RLBot

[Example of rendering drawings on screen.](https://gfycat.com/PrestigiousNaiveAndalusianhorse)

An incredibly useful new addition to RLBot v4 is the rendering feature. It allows you to draw objects on screen, which can make debugging and testing your bot so much easier.


The renderer object is built into the BaseAgent class, so you don't need to import anything other than the BaseAgent. Each time you want to render something, you start with `self.renderer.begin_rendering()` and end with `self.renderer.end_rendering()`. The rendering code goes in between the `begin_rendering()` and `end_rendering()`. Let's take a look at an example:

    class RenderingTutorial(BaseAgent):
        def get_output_vector(self, game_tick_packet):
            self.renderer.begin_rendering()
            self.renderer.draw_rect_2d(20, 20, 200, 200, True, self.renderer.black())
            self.renderer.end_rendering()
            
            return [0, 0, 0, 0, 0, 0, 0, 0]

We can see here that every `get_output_vector` call, the on-screen drawings get updated. In this example, the `draw_rect_2d` method is used. Let's go over all the methods you can use:

(Note: The argument names aren't exactly what appear in the framework itself, but the argument positions are the same)


## renderer.create_color

`create_color(r, g, b, a)`

This doesn't draw anything on screen, but it is used for creating colors that you can use for the other methods that draw on screen.

* **r, g, b, a** - Red, green, blue, alpha. From 0 to 255.



## renderer.draw_rect_2d

**[Example - draw_rect_2d(20, 20, 200, 200, True, self.renderer.black())](https://i.imgur.com/76Xmmoh.jpg)**

`draw_rect_2d(x, y, width, height, fill, color)`

This draws a rectangle on screen.

* **x, y** - The top left x and y screen coordinates for the rectangle. (0, 0) is the top left of the screen.
* **width, height** - The width and height of the rectangle.
* **fill** - If True, the entire rectangle is filled with *color*, else it is just an outline of *color*.
* **color** - The color of the rectangle. Can be `renderer.black()`, `renderer.white()`, or `renderer.create_color(r, g, b, a)`.



## renderer.draw_line_2d

`draw_line_2d(start_x, start_y, end_x, end_y)`

Draws a 2D line flat on the screen.

* **start_x, start_y** - Where the line starts.
* **end_x, end_y** - Where the line ends.



## renderer.draw_string_2d

**[Example - draw_string_2d(20, 20, 3, 3, ball_text, self.renderer.black())](https://i.imgur.com/WvxiYUN.jpg)**

`draw_string_2d(x, y, size_x, size_y, text, color)`

Draws 2D text flat on the screen.

* **x, y** - The top left x and y screen coordinates for the string. (0, 0) is the top left of the screen.
* **size_x, size_y** - The horizontal and vertical size of the text.
* **text** - The text to render.
* **color** - The color of the string. Can be `renderer.black()`, `renderer.white()`, or `renderer.create_color(r, g, b, a)`.


## renderer.draw_rect_3d

**[Example - draw_rect_3d(ball_location, 20, 20, fill, self.renderer.black())](https://gfycat.com/SharpEllipticalAmericanwirehair)**

`draw_rect_3d(location, size_x, size_y, fill, color)`

Draws a 2D rectangle in game's 3D space. Size does not change with distance.

* **location** - The 3D game location where the rectangle should be drawn. Must be a Python list or a tuple (cannot be a ctypes or flatbuffers type).
* **size_x, size_y** - The horizontal and vertical size of the rectangle.
* **fill** - If True, the entire rectangle is filled with *color*, else it is just an outline of *color*.
* **color** - The color of the rectangle. Can be `renderer.black()`, `renderer.white()`, or `renderer.create_color(r, g, b, a)`.


## renderer.draw_string_3d

**[Example - draw_string_3d((0, 0, 0), 2, 2, "Hello RLBot!", self.renderer.black())](https://gfycat.com/FairMilkyCuscus)**

`draw_string_3d(location, size_x, size_y, text, color)`

Draws 2D text in game's 3D space. Size does not change with distance.

* **location** - The 3D game location where the text should be drawn. Must be a Python list or a tuple (cannot be a ctypes or flatbuffers type).
* **size_x, size_y** - The horizontal and vertical size of the text.
* **text** - The text to render.
* **color** - The color of the text. Can be `renderer.black()`, `renderer.white()`, or `renderer.create_color(r, g, b, a)`.


## renderer.draw_line_3d

**[Example - draw_line_3d(car_location, enemy_location, self.renderer.create_color(255, 255, 0, 0))](https://gfycat.com/RemorsefulFormalJellyfish)**

`draw_line_3d(start, end, color)`

Draws a 2D line in game's 3D space. Size does not change with distance.

* **start, end** - The starting and ending 3D game locations of the line. Must be Python lists or tuples (cannot be ctypes or flatbuffers types).
* **color** - The color of the line. Can be `renderer.black()`, `renderer.white()`, or `renderer.create_color(r, g, b, a)`.


## renderer.draw_line_2d_3d

**[Example - draw_line_2d_3d(0, 0, (0, 0, 0), self.renderer.black())](https://gfycat.com/ScentedQuarterlyLemming)**

`draw_line_2d_3d(start_2d_x, start_2d_y, end_3d, color)`

Draws a 2D line which starts at screen coordinates and ends at the game's 3D coordinate.

* **start_2d_x, start_2d_y** - Where the line starts (on the screen).
* **end_3d** - Where the line ends (in 3D space). Must be a Python list or tuple (cannot be a ctypes or flatbuffers type).
* **color** - The color of the line. Can be `renderer.black()`, `renderer.white()`, or `renderer.create_color(r, g, b, a)`.


The rendering feature in RLBot is a great new addition, and it should definitely help you with making your bot. For example, you could draw the predicted ball path, or draw where the bot wants to go. Have fun with it and see what you can do!

Blocks_
