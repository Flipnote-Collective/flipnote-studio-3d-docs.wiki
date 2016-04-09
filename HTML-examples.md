##Examples

It should be noted that all of Flipnote Studio 3DS connections are done over SSL. 
The information here does not mean that we were able to intercept data. What is documented here was acquired from a RAM dump.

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

#### Keyboard

The keyboard can be toggled by an element with a special hreftype attribute. The syntax is like a function, with optional parameters:

```html
hreftype="post_keyboard(max_chars,min_chars,CodeWord,Value)"
```

These are assumed uses:
* max_chars and min_chars are the maximum and minimum lengths allowed for the entered text
* CodeWord's use is unknown, but it may be related to the POST request made when the "OK" button is tapped
* Value is the text already 'entered' in the textbox

Here is example using a kwbutton element to enter a Flipnote Studio DSi ID, as you can see, parameters can be left empty:
```html
<kwbutton src="textbox_image.gif" width="286" height="24" href="link.html" text="" color="#000000" hreftype="post_keyboard(16,,CodeWord,)">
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