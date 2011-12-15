### bootUser ( userId:string, reason:string [, callback:fn] )

Boot a user.

#### Arguments

* `userId` (required)
* `reason` (required)
* `callback` (optional)

#### Examples

```js
bot.bootUser(userId, '');
bot.bootUser(userId, '', callback);
```