# How to Increase Sharpness in Photoshop

## 1. Use Smart Sharpen or Unsharp Mask

1. Right-click the Background layer and choose **Convert to Smart Object**. This keeps the sharpening editable and allows you to hide or adjust the filter later.

2. A small page-with-badge icon appears in the lower-right corner of the layer thumbnail.

3. Go to **Filter > Sharpen > Smart Sharpen** or **Filter > Sharpen > Unsharp Mask**.

4. Use gentle settings for portraits so the edges look crisp without visible white halos:

   - **Amount:** 50–75%
   - **Radius:** 1.0–1.3 px
   - **Reduce Noise:** 10–15% in Smart Sharpen
   - **Threshold:** 3 levels in Unsharp Mask

5. Click **OK**. The Smart Filter appears beneath the Smart Object in the Layers panel.

## 2. Mask the Sharpening onto Selected Areas

Apply sharpening only to details such as the eyes, hair, eyelashes, eyebrows, lips, and clothing.

1. Click the white Smart Filters mask thumbnail in the Layers panel.

2. Press **Ctrl + I** to invert the mask to black. This hides the sharpening across the entire image.

3. Select the **Brush Tool**. If the foreground swatch is black, press **X** to switch it to white.

4. In the options bar, choose a soft round brush and set:

   - **Opacity:** 100%
   - **Flow:** 50–70%

5. Zoom to 100% and gently paint over the areas you want to sharpen.

6. Check the mask in the Layers panel: the brush strokes should appear white on a black background. Toggle the Smart Sharpen filter's eye icon to compare the result. The selected details should look crisper without adding grain to smooth skin or the blurred background.

## 3. Use the High Pass Filter

High Pass sharpening isolates edge contrast on a gray layer and can reduce the color halos sometimes produced by standard sharpening filters. It is especially useful for crisp portrait details.

1. Stamp a visible copy of your image at the top of the layer stack. To do this, press **Ctrl + Alt + Shift + E**.

2. Right-click the stamped layer and choose **Convert to Smart Object**.

3. In the Layers panel, change the stamped layer's blend mode from **Normal** to **Overlay** or **Soft Light**:

   - **Soft Light:** A subtler result for portraits
   - **Overlay:** A stronger result

4. Go to **Filter > Other > High Pass**.

5. Drag the **Radius** slider between 1.0 and 2.5 px. Adjust it until the outlines of the eyes, hair, and clothing seams appear faintly against a neutral gray background.

6. Click **OK**.

7. Lower the layer's opacity to 40–70%, or add a black layer mask and paint with white only over the eyes, eyebrows, hair, and clothing.

## 4. Use Camera Raw Texture and Detail Controls

Use these controls early in your workflow to add crispness while preserving a natural look.

1. Go to **Filter > Camera Raw Filter**.

2. In the **Detail** panel:

   - Set **Sharpening** to +20–+40.
   - Hold **Alt** while dragging the **Masking** slider to 50–80.

   The preview changes to a black-and-white view. White areas are sharpened, while black areas—such as skin, sky, and blurred backgrounds—remain untouched.

3. In the **Basic** panel, set **Texture** to +5–+15. This enhances medium-fine surface detail, such as fabric weave and hair strands, without creating the harsh dark edges that can result from using Clarity.

## 5. Use Shake Reduction for Motion Blur

Use Shake Reduction when the portrait is slightly soft because the camera or subject moved, rather than because the image is out of focus.

1. Convert the image layer to a Smart Object.

2. Go to **Filter > Sharpen > Shake Reduction**.

3. Photoshop analyzes the blur trajectory automatically. Adjust the blur trace bounds or smoothing if artifacts appear.

4. Click **OK**, then mask the effect onto the eyes and clothing if necessary to protect the skin.

## 6. Use Super Resolution or Super Zoom for Cropped Images

Use these options when a subject looks soft because you cropped deeply into the frame or began with a low-resolution image.

### Camera Raw Super Resolution

1. Open the image in Camera Raw.

2. Right-click the image preview and choose **Enhance > Super Resolution**.

3. Super Resolution doubles the image's width and height using AI reconstruction while preserving clean edges.

### Photoshop Super Zoom

1. Go to **Filter > Neural Filters > Super Zoom**.

2. Use Super Zoom to upscale and sharpen a tightly cropped portrait at the same time.

## Quick Comparison

| Method | Best use case | Portrait risk |
| --- | --- | --- |
| **High Pass** | Eyes, hair, and fabric seams | Very low; no color halos |
| **Camera Raw with Alt masking** | Whole-image edge crispness early in the edit | Low; masking protects skin |
| **Smart Sharpen / Unsharp Mask** | Final export sharpening | Medium; keep the radius near 1 px |
| **Shake Reduction** | Slight motion blur | High; mask the effect onto the eyes and clothing |
