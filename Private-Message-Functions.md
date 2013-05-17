```javascript
bot.on('pmmed', function (data) {
  var text = data.text; //text detected in the bots pm

  if (text.match(/^\/hello$/)) {
    //data.senderid is the person who pmmed the bot, so it plugs their id into the getProfile function
    //and says their name in the chatbox
    bot.getProfile(data.senderid, function (data2) {
      bot.speak('Hey! How are you @' + data2.name + ' ?');
    });

    bot.pm('hello', data.senderid); //send this text back to the sender...        
  }
});

bot.on('pmmed', function (data) {
  var text = data.text; //text detected in the bots pm

  if (text.match(/^\/God$/)) {
    //data.senderid is the person who pmmed the bot, so it plugs their id into the getProfile function
    //and says their name in the chatbox
    bot.getProfile(data.senderid, function (data2) {
      bot.speak('God is awesome @' + data2.name);
    });

    bot.pm('God is awesome', data.senderid); //send this text back to the sender...        
  }
});


bot.on('pmmed', function (data) {
  var text = data.text; //text detected in the bots pm

  if (text.match(/^\/goodbye$/)) {
    //data.senderid is the person who pmmed the bot, so it plugs their id into the getProfile function
    //and says their name in the chatbox
    bot.getProfile(data.senderid, function (data2) {
      bot.speak('Goodbye @' + data2.name);
    });

    bot.pm('Goodbye', data.senderid); //send this text back to the sender...        
  }
});

bot.on('pmmed', function (data) {
  var text = data.text; //text detected in the bots pm

  if (text.match(/^\/chilly$/)) {
    //data.senderid is the person who pmmed the bot, so it plugs their id into the getProfile function
    //and says their name in the chatbox
    bot.getProfile(data.senderid, function (data2) {
      bot.speak('You just got chilled @' + data2.name);
    });

    bot.pm('You just got chilled', data.senderid); //send this text back to the sender...        
  }
});
```