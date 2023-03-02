Many types of combat events include the position of one of the actors (typically the target). Here is an example structure of the resources objects on a damage event:

```js
"targetResources": {
  ...
  "x":-36000
  "y":52899
  "facing":-708
  ...
}
```

We have three different positional properties:
* **x**: The x-coordinate of the actor's location, multiplied by 100.
* **y**: The y-coordinate of the actor's location, multiplied by 100.
* **facing**: The direction the actor is looking at the time of the event. See below for info.

## Facing

The facing value isn't as straight forward as the rest of the values. My mathematical ability here isn't very strong so bear with me:

The game reports this value as a value in radians representing the facing of the character, where north is 0 and values increase counter-clockwise to 2π (6.28). This is different from the typical representation where 0 would represent "east".

Warcraft Logs reports this value as a negative integer, representing the facing in radians, multiplied by 100, where north is **-5π/2** and values increase **clockwise** to -π/2. These values are rounded up, so the total range is -7.86 to -1.58.

If you want a second x, y pair to represent a line from the actor's location along it's facing, you can use the following: 
```js
// Let D be some distance 
const x1 = x + D * Math.cos(facing / 100);
const y1 = y - D * Math.sin(facing / 100);
```

And if you want to transform the facing into the typical representation (0 is east, increasing counter-clockwise) you can use this: 
```js
const newFacing = Math.atan2(-Math.sin(facing / 100), Math.cos(facing / 100));
```
Or if you've already calculated the above coordinate pair,
```js
const newFacing = Math.atan2(y1 - y, x1 - x);
```