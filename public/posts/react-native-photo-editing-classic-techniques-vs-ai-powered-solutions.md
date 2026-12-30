---
slug: react-native-photo-editing-classic-techniques-vs-ai-powered-solutions
title: "React Native Photo Editing: When Do You Need AI?"
description: Build a hair-color preview in React Native, learn when to use segmentation, and fix a common bug that shifts the mask when you export a photo.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-12-29T19:27:41.691Z
updatedTime: 2026-12-29T20:25:09.060Z
chatId: f83d2d96-e8fc-4e9d-b583-fe3d0d007f79
redirects: []
---
A user picks a selfie, taps **Copper**, and drags a slider. Their hair turns red. So does the brick wall behind them.

The filter did exactly what you asked. It changed every pixel that matched a particular range of browns. The user had a different rule in mind. They wanted to change the color of their hair, whatever color the wall happened to be.

That difference is where I’d start designing a photo editor in React Native. **Who decides which pixels to edit? And does the edit need to create anything the camera never captured?**

## Three requests that sound almost identical

Consider what happens when you add three buttons to a portrait editor.

- **Warm up the photo.** Apply a color adjustment across the frame. A conventional filter can do this.
- **Warm up my hair.** Apply the same adjustment through a mask. The user can paint that mask, or a segmentation model can estimate it.
- **Give me bangs.** The camera captured a forehead where the user wants hair. A mask can tell you where to draw, but you still need a source for the new strands. A movable overlay might suit a playful preview. A convincing result across different poses and lighting may call for a generative model.

For the second button, the most useful thing AI can give you is a selection you can reuse. Once you have it, the user can try copper, burgundy and blue without running the model three more times.

## Build the color slider first

Start with one portrait and a hand-painted grayscale mask. White marks hair, black protects the rest of the photo, and gray allows a partial effect. This gives you a way to judge the color adjustment before you introduce any uncertainty about the selection.

For a single color channel, the blend looks like this.

```ts
function blendChannel(
  original: number,
  adjusted: number,
  mask: number,     // 0 to 1
  strength: number, // 0 to 1
) {
  return original + (adjusted - original) * mask * strength
}
```

Suppose the original red channel is 80 and the warm filter takes it to 160. At half strength, a fully selected pixel reaches 120. A pixel on the edge with a mask value of 0.25 reaches 90. The brick wall stays at 80 wherever the mask is zero.

The important choice is what goes into `adjusted`. Filling the hair with a flat copper color wipes out the highlights that make individual locks visible. Try shifting the hue and saturation while retaining variations in brightness. Test dark hair separately. A hue shift alone will do very little to pixels that are nearly black.

In React Native, I’d keep the selected color and slider strength in UI state and do the blending in a graphics layer such as [React Native Skia](https://shopify.github.io/react-native-skia/). The function above describes the math. Running a JavaScript loop over every pixel of a 12-megapixel photo on every slider event would be a poor way to implement it.

## Give the model one job

Once the hand-painted version looks right, replace the initial selection with a prediction. Google’s [MediaPipe Image Segmenter guide](https://ai.google.dev/edge/mediapipe/solutions/vision/image_segmenter) lists separate models for people, hair and multiple selfie categories. A person mask includes the face and shirt, so it’s a poor choice for the copper slider even if it traces the silhouette perfectly.

For a still photo, run the hair model when the image changes. Pass the resulting mask to the renderer and keep it there while the user adjusts the color. If your integration returns a confidence map, you can use it as a starting point for a soft selection. A confidence score estimates how likely a pixel is to be hair. It doesn’t measure how much of a fine strand covers that pixel.

Add a way to inspect the mask. A translucent overlay and a small **Add / Erase** brush let the user fix a missed curl or remove an eyebrow from the selection. Keep those corrections separate from the prediction so resetting a brush stroke doesn’t require another inference.

## Why the mask shifts on export

Imagine the user selects a 3000 × 4000 portrait. Your model accepts a 512 × 512 square. You preserve the aspect ratio, resize the portrait to 384 × 512, and add 64 pixels of padding on each side.

![A portrait scaled to 384 by 512 with 64 pixels of padding on each side. The hair mask must be cropped to the same central region before resizing.](/posts/images/4d01b3ebccb321e88cbebbe343fea98143d75fb410ef29b6214d9439ce045a45.png)

If you stretch the entire square mask back over the portrait, the selection contracts toward the center. The middle of the hair may look right while both temples lose their color. It’s tempting to try a better model. First, check whether you removed the padding.

For a mask returned at the same resolution as the padded input, this helper gives you the rectangle to keep.

```ts
function fittedRect(width: number, height: number, side = 512) {
  const scale = Math.min(side / width, side / height)
  const w = Math.round(width * scale)
  const h = Math.round(height * scale)
  return {
    originX: Math.floor((side - w) / 2),
    originY: Math.floor((side - h) / 2),
    width: w,
    height: h,
  }
}

// fittedRect(3000, 4000)
// { originX: 64, originY: 0, width: 384, height: 512 }
```

Use the same rectangle when placing the input photo and cropping the output mask. Then resize the cropped mask to the photo’s dimensions. If your SDK already returns a mask aligned to the original image, skip this step. Applying the correction twice creates another alignment error.

For file-based crops and resizes, [Expo ImageManipulator](https://docs.expo.dev/versions/latest/sdk/imagemanipulator/) provides both operations. If the mask is already a GPU texture, sample the corresponding rectangle directly in the renderer.

One quick test is to paint a dot near each temple, export the image, and inspect it at full size. If both dots move inward, check the padding. If they swap sides, check whether the selfie preview was mirrored. If they line up but the edge looks jagged, inspect the mask resolution.

## Apply the same reasoning to other edits

| User request | First implementation to try | When to add a model |
| --- | --- | --- |
| Soften a blemish | Let the user tap the spot and blend a small patch of nearby texture. | Users want the app to locate blemishes automatically. |
| Adjust warmth on skin | Apply a local color adjustment through a brush selection. | Selecting the face and exposed skin by hand takes too long. |
| Replace the background | Use a color key for a controlled backdrop. | Users bring photos taken in arbitrary settings. Start with person segmentation and inspect fine edges. |
| Preview a shirt | Position a garment overlay on a guided, front-facing pose. | The preview needs to handle crossed arms, folds and different poses. Evaluate virtual try-on with those examples. |

## What I’d ship first

For a hair-color preview, I’d ship one automatic selection, a correction brush, a strength slider and a press-and-hold view of the original. I’d keep the source photo untouched and save the mask, brush strokes and color settings separately. On export, I’d replay those edits at the requested resolution instead of taking a screenshot of the preview.

Before adding more styles, I’d test a dark braid against a dark jacket, loose curls in backlight, and brown hair against that brick wall. Time the initial selection, slider response and full-resolution export separately on the slowest phone you support.

If the wall turns copper, work on the selection. If the hair looks painted on, work on the color adjustment. If the preview looks right and the saved photo is wrong, work on the coordinates. Each failure calls for a different fix.
