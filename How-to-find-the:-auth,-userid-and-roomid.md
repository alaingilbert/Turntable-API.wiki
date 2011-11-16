* You have to create a facebook account for the bot (first).
* After, make sure you're able to go on turntable with that account.
* When you're done, you have to find your auth/userid for this account.
* [This bookmarklet](http://alaingilbert.github.com/Turntable-API/bookmarklet.html) give you those informations directly.


## Other way to do it:

This link show you how to find them:

http://ttdashboard.com/authkey/

(You can also open a javascript terminal (Command+Option+J (on chrome)) on turntable website, and type : `turntable.user.id` OR `turntable.user.auth`)


To find the roomId, go on a page like : turntable.fm/alaingilbert

Look at the source code of the page (Cmmand+Option+U (mac) or Control+U (Win/linux))

And you should find something like :
```js
TURNTABLE_ROOMID = '4e01710f14169c1c4400241f';
```


(this link may help you : https://github.com/alaingilbert/Turntable-API/issues/2)