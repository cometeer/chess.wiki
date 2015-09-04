# Here be pictures
![Chesspieces](https://upload.wikimedia.org/wikipedia/commons/thumb/6/6f/ChessSet.jpg/250px-ChessSet.jpg)

test

- [x] @mentions, #refs, [links](), **formatting**, and <del>tags</del> are supported
- [x] list syntax is required (any unordered or ordered list supported)
- [ ] this is a complete item
- [ ] this is an incomplete item

|abc|def|
|---|---|
|123|456|

Makes a JSON chessboard:

```javascript
function () {
    var grid = [];
    var y, x;
    var a = 0;
    for (y = 0; y <= 7; y++) {
        var rank = y + 1;
        for (x = 0; x <= 7; x++) {
            var letters = ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H'];
            var file = letters[x];
            var square = {};
            square.rank = rank;
            square.file = file;
            if ((x + y) % 2) square.color = 'white';
            else square.color = 'black';
            square.arrayLoc = a;
            grid.push(square);
            a++;
        }
    }
```