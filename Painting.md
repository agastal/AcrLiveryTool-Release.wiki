# Painting

*[Italiano](Dipingere)*

## The screen

- **Top bar**: the *File*, *Edit*, *View* and *App* menus, undo/redo, the **Car** you are working on, **Body** or
  **Windows** (the window banner, on the cars that have one) and, on the right, **Export to the game…**.
- **Sidebar**: the tools, the layers, the selected layer's settings and the base coat.
- **UV view** (*View → UV view*, or the **U** key): shows in a box over the car the texture you are building, flat,
  as the game will read it. It is off at start.
- **Night light pods** (*View → Night light pods*): shows or hides the extra lights mounted for night stages, which
  sit in front of the bumper or bonnet. They are hidden at start, so you can paint behind them; the app remembers
  your choice, and the livery's icon shows them anyway.

<table><tr>
<td valign="top"><img src="https://github.com/agastal/AcrLiveryTool-Release/raw/main/media/panel-en.png" alt="The sidebar with the buttons numbered" width="374"></td>
<td valign="top"><ol>
<li><b>Undo · Redo</b>: Ctrl+Z · Ctrl+Y.</li>
<li><b>View (V)</b>: turns the car, paints nothing.</li>
<li><b>Brush (B)</b>: paints on the selected paint layer.</li>
<li><b>Eraser (E)</b>: erases from the selected paint layer.</li>
<li><b>Gradient (G)</b>: fills the paint layer from one colour to another.</li>
<li><b>Shape (S)</b>: draws a figure that becomes a layer, editable whenever you like.</li>
<li><b>Move (M)</b>: drag on the car: moves the selected image or text.</li>
<li><b>Parts (P)</b>: shows the selected layer only on some parts: hood, doors, bumpers…</li>
<li><b>Visible</b>: the box shows or hides the layer.</li>
<li><b>+ Paint</b>: a new layer to paint on.</li>
<li><b>+ Text</b>: text to place on the car.</li>
<li><b>+ Image</b>: a logo or picture (PNG, JPG, SVG).</li>
<li><b>+ Texture</b>: a whole texture already drawn on the UV template.</li>
<li><b>Move up · down</b>: the order of the layers: the top one covers the others.</li>
<li><b>Duplicate</b>: copies the selected layer.</li>
<li><b>Delete</b>: deletes the selected layer (Ctrl+Z brings it back).</li>
</ol></td>
</tr></table>

## Moving around

| | View tool | Brush, Eraser, Gradient, Shape, Move, Parts |
| --- | --- | --- |
| Turn | left button | right button |
| Zoom | wheel | wheel |
| Pan | right or middle button | middle button |

To look at the car square on: **1**, **3**, **7** (numpad or top row) show it from the front, the right side and the
top; with **Ctrl** from the back, the left side and below. **Alt + drag** on the car, with any tool: the view jumps
to the nearest of those six, and nothing is painted.

## Tools

The tool buttons are icons: two turning arrows, a brush, an eraser, a striped rectangle, four arrows, a selection with a pointer. Hover
one to see its name and key.

- **View** (V): turns the car; nothing is painted.
- **Brush** (B) and **Eraser** (E): paint on the selected *paint* layer, straight on the car. The brush is a sphere
  in 3D: a stroke goes across doors, fenders and bumpers without seams, even where the template splits them. It
  paints only the side of the panel facing you.
- **Gradient** (G): drag on the car from where the gradient starts to where it ends; the selected *paint* layer
  fills from the **From** colour to the **To** colour (or, with **To transparent**, to nothing). Beyond either end the
  colour of that end stays, over the whole car: with a mask (the *Parts* tool) it stays where you want. **Linear**
  runs straight along the drag, as you see it; **Radial** makes circles around the start. ⇅ swaps the two colours.
  With **Left/right symmetry** the other side of the car is the same. While you drag it shows on the car, on release
  it stays; a click without a drag does nothing. When you are painting the layer's mask, the gradient hides the
  layer at the start and leaves it as it was at the end: the layer fades out.
- **Shape** (S): draw a figure on the car, as with the Parts tool's **Pen**: click for a corner point, click and
  drag for a curved one, click the first point to close it (Backspace removes the last point while you draw). The
  closed figure becomes a **shape** layer of its own, above the selected layer. With a shape layer selected and
  this tool on you can drag its points and handles (Alt: one handle alone) and change its **Colour** and **Fill**
  at any time; each change is one undo step, and a click on another shape takes it. **New shape** (Esc) starts
  another one; **Shape's view** puts back the view you drew it from (the shape is taken as you see it, so an aligned
  view, 1, 3, 7, works best). Fills:
  - **Solid**: the colour.
  - **Halftone dots**: dots of the colour, see-through between them. **Spacing** (mm) between the dots, **Dots**
    their size (at 100% they touch), **Fade** makes them smaller across the shape towards **Direction** (as you see
    the car: 0° to the right, 90° down). For the look of a printed graphic, put a dots shape over a solid one.
  - **Carbon**, **Chalk**, **Spray**: the same textures as the brushes, with **Grain** (and **Density**).

  **Left/right symmetry** and **Visible surfaces only** work as for the brush and the Pen. Opacity, blend, mask
  and material are in the layer's settings, as for any layer.
- **Move** (M): drag on the car to move the selected image or text; **Shift** + drag makes it larger or smaller,
  **Ctrl** + drag turns it (press Shift too for steps of 15°). A click on an image or a text on the car selects its
  layer (highlighted in the layer list).
- **Parts** (P): click a part of the car (the hood, a door, a bumper, a window…) and the selected layer shows only
  there; Shift+click hides a part again. The first click gives the layer a mask; hidden parts are red on the car
  while the tool is on. The status line names the part under the pointer.
  - **Whole part**: the whole piece the game fits and deforms on its own (door, hood, bumper, fender, mirror…).
    Without it, or on the body shell (roof, sides, pillars), a click takes one piece of surface.
  - **The other side too**: the matching part on the other side of the car as well.

  Three modes, at the top of the tool's box:
  - **Parts**: a click takes a part, as above.
  - **Pen**: draw a closed path over the car, as in an illustration program. Click for a corner point, click and
    drag for a curved one; click the first point to close it, then **Show inside** (Enter) or **Hide inside**
    (Shift+Enter). Drag points and handles to adjust it (Alt: one handle alone); Backspace removes the last point,
    **Clear** (Esc) starts again. The area is taken as you see it, so an aligned view (1, 3, 7) works best.
    **Visible surfaces only**: off, the path also takes what lies behind, through the car. **The other side too**
    works here as well.
  - **Colour**: click a colour on the car; the selected layer shows where the layers under it have that colour
    (Shift+click: it hides there). **Tolerance** says how different a colour may be. Clicks add up.

  Then **Fill with the brush colour**, the brush, images and texts of that layer stay inside the parts. See
  [Layers](Layers#masks).

## Brush settings

- **Brush**: twelve ready-made brushes, each with its preview: Hard round, Soft round, Spray, Chalk, Carbon
  fibre, Halftone dots, Bristles, Marker, Calligraphy nib, Spatter, Stipple, Stars. They set the tip and the variations; colour, radius and opacity
  stay yours, and everything can be changed afterwards.
- **Colour**, **Radius** (in centimetres on the car; `[` and `]` change it), **Opacity**. A circle under the pointer
  shows where and how wide the brush paints (two with the symmetry).
- **Tip**: **Round** (with **Hardness**), **Spray** (speckles: **Density** and **Grain** in millimetres), **Chalk**
  (a grain fixed on the car, like rough paper: **Density** and **Grain**), **Carbon** (a carbon fibre weave in the
  brush's colour: dark grey for classic carbon; **Grain** is the width of a strand; **Fill with the brush colour**
  then fills with carbon), **Halftone** (dots, smaller towards the brush's soft edge: a halftone fade; **Grain** is
  the spacing between the dots, and **Fill with the brush colour** fills with dots) or **Stamp** (star, square, stripe, splat,
  bristles, marker, nib, or **Load…** any image: its transparent parts, or light parts if it has no
  transparency, do not paint).
- **Variations**: **Spacing** between dabs, **Rotation**, **Follows the stroke**, **Random rotation**, **Random
  size**, **Scatter**.
- **Straight lines**: Shift + click draws a straight line from the end of the last stroke to the point clicked; held
  down, the line shows while it moves, and it stays where the button is let go. With no stroke yet, the line starts
  where it was pressed. It is straight as seen: it follows the body under it.
- **Left/right symmetry**: every dab is painted on the other side of the car too (stamps as mirror images).
- **Pen pressure**, with a drawing tablet (shown after the pen's first touch): **Radius follows pen pressure** and
  **Minimum radius**, the radius when the pen barely touches. On a Wacom tablet *Use Windows Ink* must be on in its
  properties: without it the pen arrives as a mouse, with no pressure.

Within one stroke the paint does not build up past its opacity: go over it with a new stroke to darken it.

## Undo

Ctrl+Z and Ctrl+Y (or *Edit*, or the arrows in the top bar) undo and redo every change: strokes, fills, masks,
layers added, moved or deleted, settings. The last 12 painting operations can be undone (each keeps a full copy of
the layer in video memory); other changes have no such limit.
