NOTE: we only just got our own server running, so we haven't had much chance to work all of this out yet.

More will be added very soon.

## Meta tags

All of these should be used within the ```<head></head>``` of your document.

### Precache link

.kwpcf resource caches are used to reduce the number of HTTP requests by embedding all of the page's resources into one file. They are referenced like so, and more than one can be used if necessary:

``` html
<meta name="kwprecache" content="http://www.example.com/precache.kwpcf">
```

### History management

FS3D maintains a history stack of visited pages, which can be managed using certain meta tags:

#### Clear whole stack:

``` html
<meta name="kwhistory-stack" content="clear-stack">
<meta name="kwhistory-overwrite" content="http://www.example.com/new/base/page/">
```

#### Don't add this page to the stack:

```html
<meta name="kwhistory-stack" content="no-stack"> 
```

#### Reset position:

```html
<meta name="kwhistory-stack" content="reset-pos"> 
```

### Stylesheet link

CSS stylesheets are referenced in the usual manner:

``` html
<link rel="stylesheet" type="text/css" href="http://www.example.com/path/to/stylesheet.css">
```

## Top Screen Elements

All of these should be inside the ```<fix></fix>``` tags in order to work.

### kwheadwallpaper

Displays an image referenced with the attribute `src`, the image should be 400 x 240 pix; the same resolution as the 3DS top screen. The value of the `z` attribute is the 3D depth of the image plane.

``` html
<kwheadwallpaper src="http://www.example.com/path/to/image.png" z="0">
```

### kwhead3dpicture

Same as `kwheadwallpaper`, but displays a stereographic 3D image. Rather than `src`, use `left_src` to reference the left eye image and `right_src` for the right eye image.

### kwheadtextbox

`x` and `y` give the position of the textbox, relative to the top left corner of the screen. The position value indicates the centre point of the textbox, so be weary of that.

Use `&ln;` for a newline.

Also, it seems that these can be selected in CSS by adding a `class`.

For example, this textbox will be in the centre of the screen and have white text:

``` html
<kwheadtextbox x="200" y="140" align="center" color="#FFFFFF" size="24" z="0" text="IM A TEXTBOX" valign="center">
```

### kwheadimage

Further testing needed

``` html
<kwheadimage x="200" y="140" src="http://www.example.com/path/to/image.png">
```

## TODO

### kwplayer

### kwpreloadmemo

### kwbutton

### kwbuttonfixed

### kwselector

### kwselectorfixed

### kwselectorpost

### kwcheckboxpost

### kwthumb

### kwmenubar

### kwcoinmenu

Further testing needed

## OLD Documentation

#### Meta Tags

```html
<head>
    <!-- stylesheets are referenced in the usual manner -->
    <link rel="stylesheet" type="text/css" href="stylesheet.css">

    <!-- .kwpcf resource precache -->
    <!-- (there can be more than one of these!) -->
    <meta name="kwprecache" content="precache.kwpcf">

    <!-- kwhistory-stack -->
    <!-- Other content values may be "no-stack" and "reset-pos" -->
    <meta name="kwhistory-stack" content="clear-stack">

    <!-- kwhistory-overwrite -->
    <meta name="kwhistory-overwrite" content="">

</head>
```

#### Flipnote Thumbnail list

Without coin counter display:

```html
<body>
...
    <kwmemolist page_by_memo_id="">
        <!-- Simple Flipnote thumbnail, tapping the image will play the Flipnote -->
        <!-- memo_id is important, it is used for the 'Flipnote details' link -->
        <kwmemolistthumb src="example/thumbnail.jpg" href="example/flipnote.kwz" child="" lock="" memo_id="123456" hreftype="get_kwz" coinmenu_enable="off_all">
        <!-- Flipnote thumbnail will have the 'spin-off' and 'lock' badges -->
        <kwmemolistthumb src="example/thumbnail.jpg" href="example/flipnote.kwz" child="on" lock="on" memo_id="123456" hreftype="get_kwz" coinmenu_enable="off_all">
        <!-- List button item (links to another page) -->
        <!-- (Background image is 80 x 60 px) -->
        <kwmemolistbutton href="example/next_page.html" src="button_bg_image.gif" text="Next" color="#FFFFFF">
    </kwmemolist>
...
</body>
```

With coin display (untested)

```html
<body>
...
    <kwmemolist page_by_memo_id="">
        <!-- Simple Flipnote thumbnail, tapping the image will play the Flipnote -->
        <!-- memo_id is important, it is used for the 'Flipnote details' link -->
        <kwmemolistthumb src="example/thumbnail.jpg" href="example/flipnote.kwz" child="" lock="" memo_id="123456" hreftype="get_kwz" coin="999">
        <!-- Flipnote thumbnail will have the 'spin-off' and 'lock' badges -->
        <kwmemolistthumb src="example/thumbnail.jpg" href="example/flipnote.kwz" child="on" lock="on" memo_id="123456" hreftype="get_kwz" coin"999">
        <!-- List button item (links to another page) -->
        <!-- (Background image is 80 x 60 px) -->
        <kwmemolistbutton href="example/next_page.html" src="button_bg_image.gif" text="Next" color="#FFFFFF">
    </kwmemolist>
...
</body>
```

In addition to this, you'll probably want a "Details" button inside ```<fix></fix>```:
```html
<fix>
...
    <!-- "@selected_memo_id" is replaced with the contents of the memo_id attribute -->
    <kwmemolistmenubar detail_href="example/@selected_memo_id/details.html" detail_text="Details" post_href="" post_text="">
...
</fix>
```

## `href_type` usage

### Post Flipnote

Only seen as `post_kwz(UseLockWindow,CameraNg)`, which will allow the user to optionally lock their Flipnote, and also display a note if the camera was used

### Post Comment

`post_kwc($mode)`

| `$mode`           | Usage |
|:------------------|:------|
| `simpleMode`      | default mode; only one colour can be used |
| `ProModeQuoteOff` | allows multiple colours to be used |

### Keyboard

`post_keyboard($maxLength,$value,$mode,$unknown)`

`$maxLength` is the maximum length, in characters, of the entered content.

`$value` is the content already entered in the keyboard

| `$mode`     | Usage |
|:------------|:------|
| `CodeWord`  | single line value |
| `MultiLine` | multiple lines; can be used for comments, etc |

`$unknown` has always been seen left empty so far

### Coins

(This needs to be tested)

`post_coins($starCoins, $coins, $unknown)`

`$starCoins` is the number of star coins available to the user, likewise, $coins is the number of regular coins available. There seems to be a third type, but `$unknown` has only been seen as 0 so far.

##Support:

Here is a dump of all the HTML tags found in the ROM, we can assume these are all the supported ones:

`html head body meta link div fix table td tr h1 h2 h3 h4 h5 h6 span a img hr br kwmemolistthumb kwthumb kwbuttonfixed kwselectorfixed kwheadimage kwhead3dpicture kwmemolistthumbofficial kwmemolistbutton kwbutton kwpreloadmemo kwmemolistmenubar kwmenubar kwheadwallpaper kwplayer kwselector kwmemolist kwselectorpost kwcheckboxpost kwcoinmenu kwheadtextbox`