### vote ( val:enum('up', 'down') [, callback:fn] )

Vote for the current song.

#### Arguments

* `val` (required)
  * `up`
  * `down`
* `callback` (optional)

#### Examples

```js
bot.vote('up');
bot.vote('up', callback);
```