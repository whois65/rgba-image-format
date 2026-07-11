# Raw Image Format (RIMG)
Raw RGBA8888 image format built with C

```text
image/
  ├── hmd.c          // examples, create random image
  ├── hmd.h          // struct header, struct image
  ├── jpg.c          // converter to JPG
  ├── png.c          // converter to PNG
  ├── bmp.c          // converter to BMP
  └── viewer.c       // rimg viewer
```

| Offset |                     Size | Name       | Description                   |
| -----: | -----------------------: | ---------- | ----------------------------- |
| `0x00` |                  4 Bytes | Magic      | `"RIMG1"`                     |
| `0x04` |                  4 Bytes | Width      | Image width (pixels)          |
| `0x08` |                  4 Bytes | Height     | Image height (pixels)         |
| `0x0C` |                 32 Bytes | Date       | ASCII `"YYYY:MM:DD HH:MM:SS"` |
| `0x2C` | Width × Height × 4 Bytes | Pixel Data | RGBA8888 pixels               |
