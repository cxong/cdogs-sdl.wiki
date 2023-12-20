# General Info

- Floor/room tiles are 16x12 ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/tile/tile/normal.png)
- Wall tiles are 16x24, exactly two tiles tall ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/plasteel/o.png)
- Tiles should be completely grey - they will be dynamically tinted with custom colours in-game. That is, their R, G, B values should equal.
- Some tiles have two colours ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/tile/checker/normal.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/o.png) - they use the "alt" colour in the editor. The areas that should use the "alt" colour should be in a shade of red - no G or B values.
- There are 4 types of floor/room tiles:
  - **normal** ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/tile/tile/normal.png)
  - **shadow** ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/tile/tile/shadow.png) - same as normal tiles but rendered when there's a wall above it, casting a shadow. In GIMP, use the [Brightness-Contrast tool](https://docs.gimp.org/en/gimp-tool-brightness-contrast.html) and set Brightness to -50.
  - **alt1** ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/tile/tile/alt1.png) - an alternate version of the normal tile, used for floors; a few normal tiles will be randomly turned into these
  - **alt2** ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/tile/tile/alt2.png) - an alternate version of the normal tile, used for floors; a few normal tiles will be randomly turned into these
- There are 16 types of wall tiles:
  - **o** ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/o.png) - single pillar, no walls around it
  - **n ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/n.png), e ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/e.png), s ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/s.png), w ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/w.png)** - wall ends; e.g. **n** has a single wall below it
  - **nw ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/nw.png), ne ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/ne.png), sw ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/sw.png), se ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/se.png)** - wall corners; e.g. **nw** has walls below and to its right
  - **nt ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/nt.png), et ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/et.png), st ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/st.png), wt ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/wt.png)** - wall T-sections; e.g. **nt** has walls to its left, right and below
  - **h ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/h.png), v ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/v.png)** - horizontal/vertical wall sections
  - **x** ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/steelwood/x.png) - wall cross section, has walls all around it

Refer to this ASCII diagram for the wall relations:

    nw-e     o
    |
    v     n
    |     |
    sw-h--x--ne
          |  |
          wt-et
          |  |
    w--nt-st-sw
       |
       s

- Note that wall tiles with walls below them will be half height (16x12) since the side of the wall is obscured by the wall below.
- Door tiles have variable size and are currently not tinted. Doors should have minimal colour, because there are 4 colour-coded versions corresponding to the keys. There are the following tiles:
  - Horizontal doors ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/door/office/normal_h.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/door/office/yellow_h.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/door/office/green_h.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/door/office/blue_h.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/door/office/red_h.png)
  - Vertical doors ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/door/office/normal_v.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/door/office/yellow_v.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/door/office/green_v.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/door/office/blue_v.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/door/office/red_v.png) - these are usually skinnier than the standard 16x12 tile size, but they will be centre-aligned
  - Open tiles ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/door/office/open_h.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/door/office/open_v.png) - these are displayed when the door is open, at the feet of the doors. For single-tile vertical doors, these aren't shown because they are obscured by the wall below.
  - Wall tile ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/door/office/wall.png) - these are shown on the top-most tile of a vertical wall when it is open; it represents a socket on the wall where the door slides (or retracts into?). They are variable size but will be horizontally centred and bottom aligned.

# Tips

- Make sure the textures tile properly. For continuous textures, GIMP has a [Make-Seamless plugin](https://docs.gimp.org/en/plug-in-make-seamless.html) which is a crude way of making it tile-able four-ways. For more control, e.g. two-way tiling, [do this manually](https://www.gimp.org/tutorials/Tileable_Textures/): copy the texture and move it so that the seam is in the middle, and paint the seam away.
- For floor tiles, use `tile/tile/` as a template ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/tile/tile/normal.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/tile/tile/shadow.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/tile/tile/alt1.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/tile/tile/alt2.png)
- For wall tiles, use `wall/plasteel/` as a template ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/plasteel/o.png) ![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/plasteel/w.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/plasteel/h.png)![](https://github.com/cxong/cdogs-sdl/blob/master/graphics/wall/plasteel/e.png)
- The lighting is from the top-left, so
  - Top/left edges should be bright, top-left corners should be brightest
  - bottom/right edges should be dark, bottom-right corners should be darkest
  - The top of wall tiles should be brighter than the front