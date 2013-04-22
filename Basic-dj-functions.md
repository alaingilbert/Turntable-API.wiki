How to add super basic DJ functions to your bot.

## Basic Manual DJ Commands
This bot will DJ when told to do so.
```js
var Bot = require('ttapi');
var AUTH   = 'xxxxxxxxxxxxxxxxxxxxxxxx';
var USERID = 'xxxxxxxxxxxxxxxxxxxxxxxx';
var ROOMID = 'xxxxxxxxxxxxxxxxxxxxxxxx';

var bot = new Bot(AUTH, USERID, ROOMID);

bot.on('speak', function (data) {
  var text = data.text;
  if (text.match(/^\/go$/)) {
    // Bot gets on the DJ table (if there's a spot open) on /go command
    bot.addDj();
  }
  if (text.match(/^\/stop$/)) {
    // Bot jumps off the table on /stop command
    bot.remDj(USERID);
  }
  if (text.match(/^\/skip$/)) {
    // Bot skips it's own song (if bot is the current DJ) on /skip command
    bot.skip();
  }
  if (text.match(/^\/addsong$/)) {
    // Bot adds song to the bottom of it's DJ queue on /addsong command
    bot.playlistAll(function (data) {
      bot.playlistAdd(songId, data.list.length);
    }); 
    bot.snag();
  }
});
```

## Automatic DJ Function
This bot will jump up to DJ when there is one or zero DJ's playing.
```js
var Bot    = require('ttapi');
var AUTH   = 'xxxxxxxxxxxxxxxxxxxxxxxx';
var USERID = 'xxxxxxxxxxxxxxxxxxxxxxxx';
var ROOMID = 'xxxxxxxxxxxxxxxxxxxxxxxx';
var imdjing = false;
var getdownaftersong = false;

var bot = new Bot(AUTH, USERID, ROOMID);

bot.on('roomChanged',  function (data) {
   bot.roomInfo(true, function(data) {
   // Get the DJ count upon entering the room
   var djcount = data.room.metadata.djcount;
   // If DJ count less than or equal to 1, get on decks 	
   if (djcount <= 1){
     bot.addDj();
     }
   });
});

bot.on('newsong', function (data) {
// Check if bot is the new DJ when new song begins
var djid = data.room.metadata.current_song.djid;
if (djid == USERID){
imdjing = true;
}
});

bot.on('endsong', function (data) {
// Update 'imdjing' when bot's song ends
var djid = data.room.metadata.current_song.djid;
if (djid == USERID){
imdjing = false;
}
// If triggered to get down during Bot's song, step down now
if (getdownaftersong == true){
bot.remDj(USERID);
getdownaftersong = false;
}
});

bot.on('add_dj', function (data) {
  // Check the DJ count when a new DJ steps up
  bot.roomInfo(true, function(data) {
  var djcount = data.room.metadata.djcount;
   // If there's enough DJ's now, bot steps down.	
   if (djcount >= 3){
   // If bot's song is currently playing, let's have the bot step down when it ends
   if (imdjing == true){
     getdownaftersong = true;
   } else {
     bot.remDj(USERID);
     }
   }
  });
});

bot.on('rem_dj', function (data) {
  // Checks DJ count when a DJ steps down
  bot.roomInfo(true, function(data) {
  var djcount = data.room.metadata.djcount;
    // If there aren't enough DJ's, bot steps up
    if (djcount <= 1){
    bot.addDj();
    }
  });
});
```
### Note
It wouldn't be uncommon if your bot's song got stuck while it was DJing alone, so I'd also set a timer (song length plus about eight seconds) on the new song event (and clearing the timeout on each new song). If that timer ever goes off and "imdjing" is true, then have the bot skip.