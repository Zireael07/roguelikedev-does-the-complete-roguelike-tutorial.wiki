Welcome to the roguelikedev-does-the-complete-roguelike-tutorial wiki!

# Week 1 bonus: tiles

For around a year, all iterations of my roguelike project are using isometric graphics - or to be exact, the variety of [isometric graphics used in video games](https://en.wikipedia.org/wiki/Isometric_graphics_in_video_games_and_pixel_art), as opposed to true isometric used in technical drawings.

I grew up with Baldur's Gate and other isometric games of the 90s, so this perspective holds a certain charm for me.
Moreover it allows you to represent 3D - with the only downside being an inability to rotate the camera.


***

"But I can't draw!"

No problem. There are several isometric tilesets on OpenGameArt. There are also the isometric tiles designed by David Gervais (the same guy who designed a well known Angband tileset). The isometric tiles are available alongside his other tiles at [his site](http://pousse.rapiere.free.fr/tome/)


***

In fact I used those very tiles in this project. While adding tiles support to a BearLibTerminal game is fairly straightforward (you only need to map tiles to the Unicode codepoints via **terminal.set()**), there are slight gaps between the tiles due to the fact the tiles are 54x27 but terminal cell sizes come out to 54x32 (8 cells times 8 pixels wide).

Here are some screenshots captured while making commit [8dc91dd](https://github.com/Zireael07/roguelikedev-does-the-complete-roguelike-tutorial/commit/8dc91dd163d105b048ef983f68b35933653df2d1)

![](http://i.imgur.com/PMAHK9n.png)

A graphical map with an ASCII @ representing the player. The placement would have to be slightly adjusted but ASCII-on-tiles is definitely an option.

![](http://i.imgur.com/T0eKB2t.png)

A graphical map with a tile drawn at the exact spot the coordinates used for drawing the ASCII @ pointed to. It doesn't look too pretty and it's difficult to tell which tile it's standing on, since it overlaps the border...

![](http://i.imgur.com/4eKGOvI.png)

For aesthetic reasons, the graphical tile should be drawn so that the player's feet are roughly in the middle of the tile. Fortunately BearLibTerminal allows us to draw symbols at an offset.

