The RemoteDisplay library is composed of a parent class (RemoteDisplay) with multiple classes. The child classes allow a common API to operate locally or remotely over various communication channels. Here are the public methods of the parent class:

```C
class RemoteDisplay
{
  public:
    RemoteDisplay() {_bConnected = false;}
    ~RemoteDisplay() {}
    virtual int begin() {return 0;}
    virtual void shutdown() {}
    virtual void defineButtons(int *list, int count, int active)
    { if (count > MAX_BUTTONS) count = MAX_BUTTONS;
        memcpy(_buttons, list, sizeof(int)*count);
        _button_active = active;
        _button_count = count;
        for (int i=0; i<count; i++) {
            pinMode(_buttons[i], (active == LOW) ? INPUT_PULLUP : INPUT);
        }
    }
    virtual int fill(uint16_t u16Color);
    virtual int drawLine(int x1, int y1, int x2, int y2, uint16_t u16Color);
    virtual int drawPixel(int x, int y, uint16_t u16Color);
    virtual int setWindow(int x, int y, int w, int h);
    virtual int writePixels(uint16_t *pixels, int count, uint8_t bDMA);
    virtual int drawRect(int x, int y, int w, int h, uint16_t u16Color, int bFilled);
    virtual int drawText(int x, int y, char *szText, uint8_t u8Font, uint16_t u16FGColor, uint16_t u16BGColor);
    virtual int drawEllipse(int x, int y, int r1, int r2, uint16_t u16Color, int bFilled);
    virtual int setOrientation(int angle) {_orientation = angle; return RD_SUCCESS;};
    virtual int dumpBuffer(uint8_t * buffer);
    virtual int setFont(const GFXfont *pFont, int fontIndex);
    virtual int setBitmap(uint8_t bitmapIndex, const uint8_t *pBitmap, int iBitmapSize);
    virtual int drawBitmap(int x, int y, int bitmapIndex, int stretch);
    virtual int drawIcon(int x, int y, int iconIndex, int angle, uint16_t u16FGColor, uint16_t u16BGColor);
    int getWidth() {return _width;};
    int getHeight() {return _height;};
    int getBpp() {return _bpp;};
    int getOrientation() {return _orientation;};
    virtual uint16_t getButtons();

  protected:
    int _display_type;
    int _width;
    int _height;
    int _orientation;
    int _bpp;
    bool _bConnected;
    int _buttons[MAX_BUTTONS], _button_active, _button_count;
    uint16_t crc_16(uint8_t *data, size_t size);
    uint16_t _get_buttons(void);

}; // class RemoteDisplay
```
Along with the following child classes:<br>
```C
BLEDisplay
UARTDisplay
I2CDisplay
SPIDisplay
```