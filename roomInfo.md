### roomInfo ( [[extended=true:bool, ]callback:fn] )

Get the current room informations. Do not include song log if 'extended' is false.

#### Arguments

* `extended` (optional) default: `true`
* `callback` (optional)

#### Examples

```js
bot.roomInfo(callback);
bot.roomInfo(false, callback);
```