## [Home](https://github.com/hb432/grakkit/wiki) | Grakkit | [Modules](https://github.com/hb432/grakkit/wiki/Modules)

[Index](https://github.com/hb432/grakkit/wiki/Grakkit) | [Scripts](https://github.com/hb432/grakkit/wiki/Scripts) | [Custom Commands](https://github.com/hb432/grakkit/wiki/Custom-Commands) | [Events](https://github.com/hb432/grakkit/wiki/Events) | [Web Requests](https://github.com/hb432/grakkit/wiki/Web-Requests) | Async Code | [Data Storage](https://github.com/hb432/grakkit/wiki/Data-Storage) | [Using Javadocs](https://github.com/hb432/grakkit/wiki/Using-Javadocs) | [Tweaking](https://github.com/hb432/grakkit/wiki/Tweaking)

# Async
Knowing how to asynchronously execute code is important. The simplest example of this importance is WorldEdit. In WorldEdit, things are done synchronously. This means large operations, like a massive `//set`, will freeze the server. This is where asynchronous execution comes in. When things are done asynchronously, they won't directly freeze the server. Instead, the operations will work alongside normal server operations, preventing the usual issues with synchronous code all together.

# Examples
If you're afraid your code might cause an infinite loop, you can put it in an `immediate` block:
```javascript
core.async.immediate(() => {
   while (true) {
      console.log('test');
   }
})
```

Large block change operations work smoothly with asynchronous execution:
```javascript
const chunk = server.worlds[0].getChunkAt(3, 3);
const type = org.bukkit.Material.DIAMOND_BLOCK;
let x = 0, y = 0, z = 0;
let block = (a, b, c, time) => core.async.timeout(() => chunk.getBlock(a, b, c).type = type, time)
let time = 0;
while (x < 16) {
   while (y < 256) {
      while (z < 16) {
         ++time;
         block(x, y, z, time);
         ++z;
      }
      ++y;
   }
   ++x;
}
```