# Layers

*[Italiano](Livelli)*

The livery is a stack of layers, the top one over the others. Click a layer to select it, tick it to show or hide
it; **▲ ▼** move it, **Duplicate** (two sheets) and **Delete** (the bin) do what they say.

The buttons below the list are icons: a brush, a T, a picture and a grid with a small **+** add a Paint, Text,
Image or Texture layer. Hover a button to see its name.

<table><tr>
<td valign="top"><img src="https://github.com/agastal/AcrLiveryTool-Release/raw/main/media/panel-en.png" alt="The sidebar with the buttons numbered" width="374"></td>
<td valign="top"><ol start="9">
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

## Kinds of layer

- **+ Paint**: an empty layer for the brush and the eraser. **Fill with the brush colour** covers it all (with a
  mask, only where the mask shows).
- **+ Text**: text placed on the car. Write it in the box (several lines are fine), choose the **Font** (or
  **Load…** a .ttf, .otf or .woff), **Bold**, **Italic**, **Colour**, **Outline** and its width, **Letter spacing**.
  **Warp** bends it as in Illustrator (**Arc**, **Arch**, **Bulge**, **Flag**) and **Bend** says how much, from
  -100% to 100% (negative bends the other way).
- **+ Image**: a PNG, JPG or SVG placed on the car: a logo, a number, a sponsor. It is projected on the body like a
  sticker, across panels and curves.
- **+ Texture**: a whole texture already drawn on the UV template elsewhere (in an image editor). **Alpha cut**
  makes clear the pixels less opaque than the cut, for example the template's grey left in an exported PNG.

Every car starts with its **game livery**, the **UV template** (a guide: it shows on the car but is never exported)
and an empty **Paint** layer.

## Placing images and text

With the **Move** tool, drag on the car: the image follows the surface. In the layer's settings, **Width** (in
centimetres) and **Rotation** (or, on the car, **Shift** + drag to resize and **Ctrl** + drag to turn); **On the other side too (symmetry)** repeats it on the other side as a mirror image (an arrow points forward on
both sides); text stays readable, and **Readable on the other side (not mirrored)** does the same for an image with
writing in it. **Mirror the image** flips it.

**Shape** layers are made with the **Shape** tool, which also edits them (see [Painting](Painting)); in the layer's
settings, **Edit shape** turns that tool on for the selected shape and **Shape's view** puts back the view it was
drawn from.

## Layer settings

- **Opacity** and **Blend**: Normal, Multiply, Screen, Overlay.
- **Material**: the layer's own **Roughness**, **Metallic** and **Clear coat**: a matte stripe on a glossy car, a
  chrome logo.

## Masks

**Add mask** to hide parts of a layer without erasing them. Tick **Paint the mask**: now the brush hides and the
eraser shows, and the hidden parts are red on the car. **Invert** swaps them, **Remove** drops the mask. A fill with
a mask is the quickest way to paint a clean area.

The **Parts** tool (P) makes the mask with a click: the hood, a door, a bumper show, the rest is hidden (see
[Painting](Painting#tools)). A mask made this way can be touched up with **Paint the mask** like any other.

## Base coat

Under all the layers is the car's paint, the **Base coat**: its **Colour** shows wherever the livery is clear, with
its own **Roughness**, **Metallic** and **Clear coat roughness**. A livery can be only a base coat: hide every layer
and choose the colour.

## Windows

Choose **Windows** at the top of the sidebar to paint the window banner (the windscreen strip, and on some cars the
side or rear windows), with the same tools and layers. Where the banner is clear, the glass stays. Cars whose
official template has no windows picture have no banner.
