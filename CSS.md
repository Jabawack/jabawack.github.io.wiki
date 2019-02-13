```
div, section {
    display: block; // default - width of parent
}

a, span, img {
    display: inline // default
}

display: inline-block
```

![box-sizing](https://github.com/Jabawack/jabawack.github.io/blob/master/wiki/box-sizing.png)

```
box-sizing: content-box; // default
width: 300px; height: 200px; padding: 20px; border: 5px solid black; margin: 15px;

=> total width: 380px = 300px + 2 * 20px(padding left/right) + 2 * 5px(border left/right) + 2 * 15px(margin left/right)
=> total height: 280px = 200px + 2 * 20px(padding top/bottom) + 2 * 5px(border top/bottom) + 2 * 15px(margin top/bottom)
```