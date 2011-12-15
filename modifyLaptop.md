### modifyLaptop ( laptop:enum('linux', 'mac', 'pc', 'chrome') [, callback:fn] )

Modify your laptop.

#### Arguments

* `laptop` (required)
     * `linux`
     * `mac`
     * `pc`
     * `chrome`
* `callback` (optional)

#### Examples

```js
bot.modifyLaptop('linux');
bot.modifyLaptop('linux', callback);
```