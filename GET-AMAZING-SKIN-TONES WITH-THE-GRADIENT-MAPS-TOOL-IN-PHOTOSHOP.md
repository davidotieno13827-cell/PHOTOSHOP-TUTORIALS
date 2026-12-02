# Get Amazing Skin Tones with the Gradient Map Tool in Photoshop

Use this technique to create even, consistent skin tones for a subject.

## Create and Set Up the Gradient Map

1. Select the Background layer and duplicate it.
2. Go to **Adjustments** and select **Gradient Map**. This applies a gradient of colors to the image and creates a new layer called **Gradient Map 1**.
3. The gradient may initially appear white. The small rectangle to the left is the layer mask.
4. Hide the Gradient Map layer by clicking its eye icon. Select the gradient thumbnail (the small gradient rectangle) on the layer.
5. If you cannot see the Properties panel, open the **Window** menu and make sure **Properties** is checked.
6. In the Properties panel, click the gradient to open the Gradient Editor.
7. You will sample colors from the image to create a gradient that matches the subject's skin tones. Before sampling, set up the Eyedropper Tool:
   - Set **Sample Size** to **5 by 5**.
   - Set **Sample** to **All Layers**.
   - Check **Show Sampling Ring**.
8. In the Gradient Editor, set **Gradient Type** to **Solid** and **Smoothness** to **100%**.
9. Select the small color stop at the far left of the gradient. Set its **Location** to **0**, click the color option, and sample a dark skin tone from the subject. Click **OK** to return to the Gradient Editor.
10. Select the color stop at the far right of the gradient. Set its **Location** to **100**, click the color option, and sample a bright skin tone from the subject. Click **OK**.
11. Select the middle of the gradient and set its **Location** to **50**. Click the color option, then sample a midtone from the subject's skin. Click **OK**.
12. The gradient should now map the subject's skin from the darkest tone through the midtone to the brightest tone. Click **OK** to close the Gradient Editor.
13. Turn the Gradient Map layer back on. The gradient colors will appear across the image.
14. With **Gradient Map 1** selected, change its blend mode from **Normal** to **Color**.

## Apply the Effect to the Subject

1. Select the duplicate Background layer you created earlier.
2. In the options bar at the top, choose **Select**, then **Subject**.
3. Click the **Add Layer Mask** icon to create a mask from the subject selection.
4. Drag this mask onto the Gradient Map layer's mask. When Photoshop asks whether you want to replace the existing mask, click **Yes**. This limits the effect to the subject.
5. To limit the color effect to the subject's skin, select the Gradient Map layer at the top of the layer list.
6. Select the **Brush Tool** and use these settings:
   - **Brush:** Soft Round
   - **Mode:** Normal
   - **Opacity:** 100%
   - **Flow:** 100%
   - Make sure the foreground and background colors are black and white.
7. The white areas of the layer mask reveal the effect. Paint with black to hide the effect from areas that are not skin, such as the hair. Select the layer mask, make the brush smaller as needed, and paint over those areas.
8. Continue painting over any other non-skin areas affected by the gradient.
9. To switch to the default black-and-white foreground/background colors, press **D**. You can also click the small overlapping color squares near the bottom-left of the toolbar.
10. To reveal or restore the effect on skin areas, paint on the mask with white.

## Optional Color and Contrast Adjustments

1. To refine the colors further, select the Gradient Map layer and add a **Hue/Saturation** adjustment layer above it.
2. In the Hue/Saturation Properties panel, select **Reds** and lower **Lightness** slightly to reduce the orange tones in the skin.
3. You can also add a **Black & White** adjustment layer. Change its blend mode from **Normal** to **Multiply**, then lower its opacity to add contrast to the subject's skin.
4. Toggle the Background layer's visibility to compare the before-and-after skin tones.
