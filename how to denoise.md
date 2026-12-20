# How to Reduce Noise in Photoshop

This workflow is especially useful after frequency separation, sharpening, or strong tonal adjustments have made image noise more noticeable. It uses Camera Raw as a Smart Filter so you can fine-tune or remove the effect later.

## 1. Create a Smart Object for Noise Reduction

1. Select the top layer in your layer stack.
2. Create a stamped visible layer—a merged copy of the visible layers—by pressing **Ctrl + Alt + Shift + E** (Windows) or **Cmd + Option + Shift + E** (Mac).
3. Right-click the new layer and choose **Convert to Smart Object**.
4. Rename the layer **Denoise**.

## 2. Apply Noise Reduction in Camera Raw

1. With the **Denoise** layer selected, choose **Filter > Camera Raw Filter**.
2. Zoom to 100% and open the **Detail** panel.
3. Start with these settings, then adjust them to suit the image:

   - **Color Noise Reduction:** 20–30 to reduce colored speckles, particularly in shadows.
   - **Luminance Noise Reduction:** 15–25. Increase gradually, stopping before skin or hair looks smudged.
   - **Detail:** 50–65 to help retain fine edges and fabric texture.

4. Click **OK** and inspect the image at 100%. Look for reduced color speckles and luminance grain while checking that eyelashes, lips, hair, and clothing details remain natural.

## 3. Protect Fine Details with the Smart Filter Mask (Optional)

If noise reduction softens important details, mask the effect away from those areas:

1. In the Layers panel, click the white Smart Filters mask beneath the **Denoise** layer.
2. Select the **Brush Tool** (**B**) and a soft round brush. Set the foreground color to black.
3. Paint gently over details you want to preserve, such as the eyes, eyebrows, lips, and teeth. Start with a low brush opacity or flow and build gradually.

Black on the mask hides the noise-reduction effect and restores the underlying image in the painted areas; white reveals it again. Toggle the Smart Filter visibility to compare the result.

## Alternative: Check the Frequency-Separation Layers

If you already have frequency separation in your layer stack, check whether most of the visible grit is on the high-frequency layer. If so, try lowering that layer's opacity slightly—for example, to 70–85%. This can reduce the appearance of excess texture, but may also soften fine detail, so compare the result carefully.
