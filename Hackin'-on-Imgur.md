# Desktop Helpful functions

Console log all events from the Gallery class' emitter:
```
(function() {
    var classList = {
        gallery: Imgur.Gallery
    };
    for (var c in classList) {
        try {
            var instance = classList[c].getInstance();
            for (var k in instance._.emitter.callbacks) {
                Imgur.Gallery.getInstance()._.emitter.on(k, this, function() {
                    console.log('Event: "' + k + '" triggered by "' + c + '"');
                }) 
            }
        } catch (e) {}
    }
})();
```

# Helpful mobile reference
Get the current image hash: `Imgur.Router.getInstance().header.id`
