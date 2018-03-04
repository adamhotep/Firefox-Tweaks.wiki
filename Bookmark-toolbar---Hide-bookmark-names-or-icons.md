These two styles allow for more items on your bookmark toolbar, effectively implementing the functionality of the [Roomy Bookmarks Toolbar](https://addons.mozilla.org/en-US/firefox/addon/roomy-bookmarks-toolbar/) add-on that does not work with webextensions as required by Firefox 57+ (Firefox Quantum).

```css
/* Hide bookmark names that start with a space (hover text has full name). */
#PlacesToolbarItems .bookmark-item[label^=" "]:not([label$=" "]) { width:16px; }

/* Hide bookmark icons whose names end with a space. */
#PlacesToolbarItems .bookmark-item[label$=" "] > image { display:none; }
```

The first style states that within your toolbar, bookmark items whose labels *start* with a space (but do not end with a space, in order to prevent conflicting with the second style), the width should be exactly 16 pixels wide.  You'll still get the full name when you hover your cursor over the bookmark.

The second style states that within your toolbar, bookmark items whose labels *end* with a space shouldn't display their icon at all. This is particularly useful for bookmark folders, or just bookmarks you want to describe more briefly, say with an emoji (in which case I suggest referring to the [Firefox Emoji List](https://mozilla.github.io/fxemoji/dist/FirefoxEmoji/).

This does not affect bookmarks that aren't in the top level (so if you have a folder on your bookmarks toolbar, none of its contents will be affected).