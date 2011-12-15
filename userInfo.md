### userInfo ( [callback:fn] )

Get the current user informations.

#### Arguments

* `callback` (optional)

#### Examples

```js
bot.userInfo(callback);
/*
{ name: '@alain_gilbert',
  success: true,
  created: 1307237135.77,
  msgid: 1,
  laptop: 'mac',
  fbid: 'xxxxxxxxx',
  userid: 'xxxxxxxxxxxxxxxxxxxxxxxx',
  acl: 0,
  fans: 161,
  points: 4113,
  avatarid: 23,
  email: 'xxxxxxxxxxxxx@hotmail.com' }
*/
```