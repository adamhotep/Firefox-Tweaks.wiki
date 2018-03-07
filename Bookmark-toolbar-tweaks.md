## Roomy bookmarks

These two styles allow for more items on your bookmark toolbar, effectively implementing the functionality of the [Roomy Bookmarks Toolbar](https://addons.mozilla.org/en-US/firefox/addon/roomy-bookmarks-toolbar/) add-on that does not work with webextensions as required by Firefox 57+ (Firefox Quantum).

These tweaks do not affect bookmarks that aren't in the top level (so if you have a folder on your bookmarks toolbar, none of its contents will be affected).

```css
/* Hide bookmark names that start with a space (hover text has full name). */
#PlacesToolbarItems .bookmark-item[label^=" "]:not([label$=" "]) { width:16px; }

/* Hide bookmark icons whose names end with a space. */
#PlacesToolbarItems .bookmark-item[label$=" "] > image { display:none; }
```

The first style states that within your toolbar, bookmark items whose labels *start* with a space (but do not end with a space, in order to prevent conflicting with the second style), the width should be exactly 16 pixels wide.  You'll still get the full name when you hover your cursor over the bookmark.

The second style states that within your toolbar, bookmark items whose labels *end* with a space shouldn't display their icon at all. This is particularly useful for bookmark folders, or just bookmarks you want to describe more briefly, say with an emoji (in which case I suggest referring to the [Firefox Emoji List](https://mozilla.github.io/fxemoji/dist/FirefoxEmoji/).

### Advanced tip: zero-width characters

Since the trailing space character is technically visible (it adds space after the bookmark), my personal userChrome.css uses the ZERO WIDTH SPACE character (U+200b), also called "ZWSP" in place of the trailing space.  This still works very well, but it would be difficult to recognize, enter, or even transcribe.  If you just want to cut and paste it, there is a ZWSP character between the angle brackets in this code block: `<​>`.

## Custom favicons

Another lost functionality in Firefox Quantum is the ability to have an add-on change the icon of a bookmark or bookmark folder.  The above styles allow removing the text or using an emoji in place of the icon, but they can't specify custom icons.  Here's how to do that:

```css
/* bookmark icon definitions {{{ */
:root {
  --ico-firefox: url("data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAMAAAAoLQ9TAAAABGdBTUEAALGPC/xhBQAAAAFzUkdCAK7OHOkAAAAZdEVYdENvbW1lbnQAQ3JlYXRlZCB3aXRoIEdJTVBXgQ4XAAAACXBIWXMAAA1hAAAN/wHT5sW6AAACE1BMVEXcOtquVhD/oQAJ7/H98QD/AH//dQD1pwDphAANlJj/7wDo+f//qADXuCgV9Ov/UQCELwBWKQCNIACLPwGTPwD/TQDXPwCMbkq7Yxl2MwC4bSaeYjDSdimtaSz83QK8bBOzdlcC+/0ovMb/cQCoSADqYQBGa31UboDy1w0J7fX/43xokqvdhSW3RwTASAPbdR2fVxLUYRfEXRXQexO1VATdeiTdjxrmbBG3OwLVfhfMcyTDUBPwezDmfx7rhCTnhSDrjRu1NQ2fWCTYiRagdjzXgDa6YhS7XjcxRGZcMDY5ZKCPcSp2we1BYImewvjj2Y2YMACDMAWwTAHTWCTQZTvZiCe3WhXRcBPcfh3SbCjxhiewcjfrlirTchfEcSHPUAq/Tg6sKwDSiymeFgB6HgBhDwDjdyS+dDL7lFyLTTKiXl2APBV1SDXriyvgeTWEcoheNBBBMB7on23IeRJpbJdYUlRjVDfxoW6HfF46MAjqqTpYjphONBudkV3dikVYndSrt3dCfY9GgMAnY2tIk70mRYXNoTk6P0LOuWpnn9BFcHaCm2F+sr0eLUr4sjU8XWJEfahAUW/CcUORr+17LgxyoMG3g3gHBjC/aA+IXjZhWytgeFT0wFPutFCfWwDx0nekVQDIm2TouG63h1k+TCvpojjCv3y+flmSX0rHyfy1wu6EZ1C9nXRgPSrOxMzOt8GRjYjGoz+hAAAAQ3RSTlMB/B0JEg4JDwYFJhktFRsWv8eP/v4rqunZrurJ/tlH/NgOJzuwtfn9ICte/P/////////////////////////////+pJeX1gAAARVJREFUGNNjYGDgZGbR0uDl0+RTZOZkAAN2rjWrN6hrqymBBdjFXeSclq9dt8pvan8FFws7A090UrHbpBXrV06e0FXrzcXCEBLp4KBTN8Vzup9Pc0PHTCaGYBtb+1xX92m9nfWN3f6LeRis9e3s0vLKa3p8mnxnL1uowqBram9rk1FUVt3i5bvEf5EBQ1BEjEmyY3ahh1frxFnz585jMDE2s0x0TM3JL/Fo956zdAGDWJizWWyCtXuWZ2llW98MVQbRwFBjS/14i5TMApcqZ0ZlBlYhER0dfXM9RoN0Vx15BTYGVn4BA6vwKHPTOCsZN1l2VgYOdhZBYSM9Q0MjRilpJg5uBjYOThanAF1dC10JSSY2Dm4AlEFHSrAQG+QAAAAASUVORK5CYII=");
} /* end bookmark icon definitions }}} */

#PlacesToolbarItems .bookmark-item[label="firefox "] {
  background-image:var(--ico-firefox) !important;
  width:2em; background:no-repeat center; color:transparent!important;
}
```

Just put the full folder name in that `[label="firefox "]` area.  (TODO: explain how to convert images to base64.)

(The `{{{` and `}}}` trigger folding in vim so you can collapse the disgustingly large blocks of base64 text.)