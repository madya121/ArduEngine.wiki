Extends from [ArduObject](https://github.com/madya121/ArduEngine/wiki/ArduObject)

## Variable
1. `int16_t x, y`. Position of the top left corner.
2. `int16_t w, h`. Width and height of the rectangle.
3. `uint8_t color`. The color of the rectangle `0` means black, `1` means white.
4. `bool isFill`. Fill the rectangle.

## Method
1. Constructor.
```
ArduRect()
ArduRect(int16_t _x, int16_t _y, int16_t _w, int16_t _h, uint8_t _color, ArduEngine &engine)
```
2.  `Update()`. This method will be called once every frame.
```
virtual void Update(ArduEngine &engine)
```