Since iOS 7, users can select their preferred text size from Settings -> General -> Text Size. This is a feature based on Dynamic Type.

Baker natively supports Dynamic Type for all the framework UI components.

To support Dynamic Type in HTML pages, you can use the `-apple-system-*` CSS fonts. For example:

```html
<div style="font:-apple-system-headline">This is the headline...</div>
<div style="font:-apple-system-body">...and this is a body</div>
```

The text in the examples will be automatically scaled to match the Text Size selected by the user. Moreover, it will use the same font family, style and size that is used by the app UI.

For more information, see issue [#1174](https://github.com/Simbul/baker/issues/1174), this [post by Thomas Fuchs](http://mir.aculo.us/2013/09/16/how-to-create-a-web-app-that-looks-like-a-ios7-native-app-part-1/) or Session 600 from WWDC 2013.