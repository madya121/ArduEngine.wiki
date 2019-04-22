Extends from [ArduObject](https://github.com/madya121/ArduEngine/wiki/ArduObject)

## Variable
1. `int16_t x, y`. Position of the text.
2. `uint8_t size`. Size of the text.
3. `char text[64]`. The string of the text.

## Method
1. Constructor
```
ArduText(int16_t _x, int16_t _y, const char *_text, ArduEngine &engine)
```
2. `void SetText(const char *_text)`. Set text from a string.
3. `void SetText(int16_t _number)`. Set text from a number.
4. `void SetSize(uint8_t _size)`. Set the size of the text.
5. `void SetPosition(int16_t _x, int16_t _y)`. Set the position of the text.