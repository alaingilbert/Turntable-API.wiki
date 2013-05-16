You cannot delete the currently playing song, however you can delete it after you play it (best) or any time. This sample shows you how to delete the last played song.

```js
    bot.playlistAll(function(playlist) {
        bot.playlistRemove(playlist.list.length - 1);
    });
```

this is the new way of doing it
```js
bot.playlistRemove(-1); //removes from the end
```