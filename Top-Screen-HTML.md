# Top Screen Elements

All of these need to be inside the ```<fix></fix>``` element in order for them to display.

## Flipnote Player

To play a Flipnote on the top screen, `kwplayer` is used alongside `kwpreloadmemo`. To my understanding, `kwpreloadmemo` will ensure that the Flipnote is loaded before the page is shown to the user.

```html
<kwpreloadmemo src="http://www.example.com/path/to/flipnote.kwz" srctype="get_kwz">
<kwplayer>
```

The player controls on bottom screen can be hidden by giving the `menu="off"` attribute to `kwplayer`.

## Images

### kwheadwallpaper

Displays an image referenced with the attribute `src`, the image should be 400 x 240 pix; the same resolution as the 3DS top screen. The value of the `z` attribute is the 3D depth of the image plane.

``` html
<kwheadwallpaper src="http://www.example.com/path/to/image.png" z="0">
```

### kwhead3dpicture

Same as `kwheadwallpaper`, but displays a stereographic 3D image. Rather than `src`, use `left_src` to reference the left eye image and `right_src` for the right eye image.

### kwheadimage

Draw an image of any size at position `x`, `y`. Note: the origin point of the image is the centre.

``` html
<kwheadimage x="10" y="10" src="http://www.example.com/path/to/image.png">
```

## Text

### kwheadtextbox

Draw text at position `x` and `y`. Note: the origin point of the textbox is the centre.

Use `&ln;` for a newline.

Also, it seems that these can be selected in CSS by adding a `class`.

For example, this textbox will be in the centre of the screen and have white text:

``` html
<kwheadtextbox x="200" y="140" align="center" color="#FFFFFF" size="24" z="0" text="IM A TEXTBOX" valign="center">
```