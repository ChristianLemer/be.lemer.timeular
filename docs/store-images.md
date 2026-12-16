# Store images

*How the App Store images were made, so the next one starts here.*

Build #1 was rejected because its app image was the icon on a coloured background. Homey wants a **lively app image** (a lifestyle photo) and a **driver image showing the device on white**. The icons (`icon.svg`) are drawn by hand and were accepted as they are. Never use them as images.

## Recipe

1. **Reference photo.** Photograph the real tracker on a table in daylight, three-quarter view, sharp. Take it in the target orientation: landscape for the app image, square for the driver image. In edit mode the model tends to keep the shape of the attached image.
2. **Generate.** Use Nano Banana (Gemini image): attach the photo and paste the matching prompt below. Choose the aspect ratio in the tool if it offers one. Pro at 2K leaves room to crop.
3. **Check the tab.** The black tab must read **TIMEULAR**, the real marking. Models misspell it ("TMEULAR"). Fix it with an edit: `Fix the text on the black tab so it reads exactly "TIMEULAR"; keep everything else identical.`
4. **Derive the sizes** (ImageMagick):

```sh
# app image: centre-crop a 3:2 render to 10:7, then three sizes
for s in "small 250x175" "large 500x350" "xlarge 1000x700"; do set -- $s
  magick app.jpeg -gravity center -crop 2423x1696+0+0 +repage -resize $2! -strip "assets/images/$1.png"; done
# driver image: force the near-white background to pure white, then three sizes
for s in "small 75" "large 500" "xlarge 1000"; do set -- $s
  magick driver.jpeg -fuzz 2% -fill white -opaque white -resize ${2}x${2}! -strip "drivers/tracker/assets/images/$1.png"; done
```

The crop width `2423` assumes a 2528×1696 render. For another size, use height × 10 / 7.

| Image | Folder | Sizes |
|---|---|---|
| App | `assets/images/` | 250×175, 500×350, 1000×700 |
| Driver | `drivers/tracker/assets/images/` | 75×75, 500×500, 1000×1000 |

## Prompts

Keep the brand marking on the tab: it is the real device's appearance. Do not use the brand anywhere else.

### App image (landscape 3:2)

```
Reference: the attached photo shows a Timeular Tracker (formerly ZEI), an
eight-sided octahedron Bluetooth time-tracking die. Keep its exact shape,
colour, material and proportions.

Purpose: hero image for a Homey smart-home App Store listing. The app turns the
die into a physical scene selector: turning it to a face changes the room's
lighting and mood.

Scene: the die resting on one face on a light oak coffee table in a cozy, modern
living room in the evening. Warm lamp light on the left, a dimmed TV glowing in
the blurred background, a mug and a small plant nearby. The die is the clear
subject, in sharp focus, slightly off-centre; shallow depth of field, soft bokeh.
Photorealistic, editorial, lively and inviting. 35mm lens, camera slightly above
table height.

Leave generous empty space around the die on all sides so the image can be
cropped without cutting the object.

No people, no watermark. Landscape 3:2.
```

### Driver image (square 1:1)

```
Reference: the attached photo shows a Timeular Tracker (formerly ZEI), an
eight-sided octahedron Bluetooth die. Keep its exact shape, colour, material and
proportions.

Purpose: device image for a Homey App Store listing; it must show the device
clearly and recognisably on a white background.

Product packshot isolated on pure white (#FFFFFF), seamless, no horizon line.
The die rests on one face, three-quarter view from slightly above, three faces
visible. Soft, even studio lighting, a very subtle contact shadow, nothing else
in frame. Centred, filling about 70% of the frame.

Leave generous empty space around the die on all sides so the image can be
cropped without cutting the object.

Photorealistic, crisp edges. No props. Square 1:1.
```

If the die drifts from the photo, prepend: `Do not redesign the die; copy it from the photo.`

## History

- **v1.0.1** (2026-11-29): app image from the living-room render, after a tab fix; driver image from the packshot. Made from photo `IMG_1188`.
