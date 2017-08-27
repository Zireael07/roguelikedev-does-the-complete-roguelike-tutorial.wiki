# Final week bonus: splitting up

The main.py file has 918 lines of code. We have decided (for any reason) that this is too much. Therefore we need to split the code across several files. As long as you put your files together in the same folder (or its subfolders), Python will be able to find them.

## Renderer

![](http://i.imgur.com/XFhL50B.png)

Drawing-related functions start at line 488... and end at line 649. That is a whooping 200 lines all begging to be split off into a separate file. Let's call it renderer.py.

![](http://i.imgur.com/zXHm9XV.png)

We copy our 200 lines to a separate file and our IDE lits up like a Christmas tree. Let's deal with that.

'constants', 'libtcod' and 'blt' are all underlined. Fortunately it's a quick fix.

![](http://i.imgur.com/A0ReABH.png)

We made our file utf-8 for extra safety since we're using some exotic characters when drawing, and imported the required stuff. We only have one error to fix. Our draw_map function relies on libtcod.map_is_in_fov, which requires a fov map to be passed.

Let's do this.
![](http://i.imgur.com/XxZ43Ok.png)

No more errors for renderer.py. We switch back to main.py and see a couple lines highlighted in red.

Let's add _import renderer_ at the top and then append _renderer._ (remember the dot!) before all the functions that are complaining:
* draw_iso (line 127)
* draw_map (line 494)
* draw_messages (line 503)
* inventory_menu (line 659)

No more errors in the IDE, it seems. Let's give the game a spin!

Uh-oh, it crashes. Fortunately the traceback tells us exactly what we forgot:

> Traceback (most recent call last):
  File "F:/roguelike/development/roguelikedev-does-tutorial/main.py", line 757, in <module>
    game_main_loop()
  File "F:/roguelike/development/roguelikedev-does-tutorial/main.py", line 589, in game_main_loop
    draw_game()
  File "F:/roguelike/development/roguelikedev-does-tutorial/main.py", line 494, in draw_game
    renderer.draw_map(GAME.current_map)
TypeError: draw_map() takes exactly 2 arguments (1 given)

That's right, draw_map now takes 2 arguments. Let's pass in our FOV_MAP global:
![](http://i.imgur.com/GoW4Mge.png)

Run the game - it works now. This concludes part 1 of the splitting up, see [ a398292](https://github.com/Zireael07/roguelikedev-does-the-complete-roguelike-tutorial/commit/a398292b0e28f0cff918d6c190c67455de33a587)
