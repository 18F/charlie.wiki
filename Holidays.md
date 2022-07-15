# Charlie developer documentation > Holidays

This utility originally included the `getNextHoliday` utility currently found in
[[Dates]], but as that one was created to include more date functionality, this
utility got shortened to just containing a map.

## `property` emojis

The `emojis` object is a `Map` linking official holiday names to potentially
appropriate Slack emojis.

Example:

```javascript
const {
  holidays: { emojis },
} = require("../utils");

emojis.get("Thanksgiving Day"); // returns ":turkey:"
emojis.get("Septober"); // returns undefined
```
