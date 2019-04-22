Extends from [ArduRect](https://github.com/madya121/ArduEngine/wiki/ArduRect)

## Variable
1. `image`. Image of the sprite.
```
const uint8_t *image
```

## Method
1. Constructor.
```
ArduSprite(int16_t _x, int16_t _y, int16_t _w, int16_t _h, uint8_t _color, const uint8_t *_image, ArduEngine &engine)
```

2. `Update()`. This method will be called once every frame.
```
virtual void Update(ArduEngine &engine)
```