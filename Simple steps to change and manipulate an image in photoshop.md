# Simple Steps to Change and Manipulate an Image in Photoshop

This workflow places a subject onto a new background, then refines the edges, lighting, and color so the composite looks more cohesive.

## Prepare the Images

1. Open the clean background image you want to use.
2. Open the image containing the subject whose background you want to change. You should now have both images open in Photoshop.
3. If needed, use the **Crop Tool** on the subject image to set its framing and proportions. Enable **Content-Aware** in the options bar if you want Photoshop to fill areas exposed by the crop, then press **Enter** to apply it.
4. If there are unwanted areas to remove, use the **Rectangular Marquee Tool** to make a rough selection around them. Invert the selection if needed so the area you want to remove is selected, then use **Edit > Content-Aware Fill** and confirm the result. Use the Brush Tool to clean up any remaining imperfections.

## Separate the Subject

1. On the subject image, choose **Select > Subject** or use the **Quick Selection Tool** to select the subject.
2. Zoom in and inspect the selection edges. Refine them as needed so the subject is cleanly separated from the background.
3. Duplicate the Background layer to preserve the original.
4. With the duplicate selected and the subject selection active, choose **Layer > New > Layer Via Cut**. Rename the resulting subject layer **Subject**.

## Add and Fit the New Background

1. Select the clean background image. If needed, use the **Crop Tool** to adjust its framing to suit the subject image.
2. Lock the original background layer to protect it.
3. Use the **Move Tool** to drag the background into the subject document. Place the new background layer beneath the **Subject** layer.
4. Use **Ctrl+T** (Windows) or **Cmd+T** (Mac) to resize and position the background so it fits the composition. Press **Enter** to confirm.

## Blend the Subject with the Background

1. Duplicate the **Subject** layer. Set the lower subject copy's blend mode to **Overlay** to help integrate the subject with the scene.
2. If the original background is too bright, add a **Curves** adjustment layer to the background and adjust it until the tones work better with the subject.
3. To restore or refine shadows, add a mask to the relevant adjustment layer and paint on the mask to control where the adjustment appears.
4. Add a mask to the Overlay subject copy. Paint on the mask to reduce the Overlay effect in areas where it looks too strong. Lower the brush opacity or flow for more gradual blending.
5. To refine an uneven ground area, duplicate the background layer, add a mask, and paint on the mask to blend or reveal the areas you want.

## Refine Brightness and Color

1. Select the background copy and add another **Curves** adjustment layer. Adjust the curve to brighten the image as needed.
2. Add a **Color Lookup** adjustment layer and choose a lookup table to apply an overall color grade.
3. Adjust the grade so the subject and background feel more consistent. Check that the subject's skin tones still look natural.
4. If the subject needs to stand out more, add or adjust a **Curves** layer for the background to darken it slightly.
5. To apply final adjustments to the combined image, create a stamp-visible layer by pressing **Ctrl+Alt+Shift+E** (Windows) or **Cmd+Option+Shift+E** (Mac).
6. With the merged layer selected, choose **Filter > Camera Raw Filter** and make any final adjustments. Click **OK** to apply them.
