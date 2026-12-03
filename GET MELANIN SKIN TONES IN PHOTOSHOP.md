# Create Melanin Skin Tones in Photoshop

## Prepare the Image

Before color grading, make sure the image has a warm white balance. Images with warm white balance are easier to color grade for this melanin skin-tone look.

## Build the Color Grade

1. Add a **Black & White** adjustment layer.
2. Lower its opacity to around **15%**.
3. Add a second **Black & White** adjustment layer. Change its blend mode from **Normal** to **Multiply**, then lower its opacity to around **21%**.
   - These opacity values are starting points, not fixed settings. Adjust both layers to suit the image and the look you want.
4. Add a **Hue/Saturation** adjustment layer. In the channel menu, select **Master**, then select **Reds**. Skin tones often fall in the red range in the HSL controls. Lower **Lightness** until the skin tone looks the way you want.
5. If the image looks too warm, add a **Selective Color** adjustment layer. Select **Reds**, reduce the yellows slightly, and add some cyan to refine the color.
6. Add another **Black & White** adjustment layer, set its blend mode to **Multiply**, and lower its opacity to around **6%**.
7. Add one final **Hue/Saturation** adjustment layer. Select **Yellows**, then lower their **Lightness** and **Saturation** until you achieve the desired look.

## Export the Grade as a LUT

1. Leave the adjustment layers ungrouped while exporting the LUT.
2. Choose **File > Export > Color Lookup Tables**.
3. Add copyright information if you wish.
4. Select the **CUBE** format for the 3D LUT. Set **Grid Points** to **32** and **Quality** to **Medium**.
5. Click **OK**, choose where to save the LUT, name it **melanin**, and click **Save**.
6. After saving the LUT, group the adjustment layers you used to create the grade. Hide the group temporarily.

## Apply the LUT and Mask It to the Skin

1. Add a **Color Lookup** adjustment layer.
2. In the Properties panel, open the **3D LUT** menu and choose **Load 3D LUT**.
3. Browse to the location where you saved the LUT, select **melanin**, and click **Open**. This applies the color grade you created.
4. To keep the LUT from affecting the background, select the Color Lookup layer mask and press **Ctrl+I** to invert it. The mask will turn black and hide the effect.
5. Select the **Brush Tool** and use a **Soft Round** brush with **Hardness** at **0%**, **Opacity** at **100%**, and **Flow** at **100%**. Make sure black and white are your foreground and background colors.
6. Set white as the foreground color and paint on the black mask over the subject's skin to reveal the effect. Paint over all the skin areas where you want the grade to appear.
7. If you paint outside the skin, press **X** to switch the foreground color to black, then paint over the excess to hide the effect in those areas.

On layer masks, black hides the effect and white reveals it.
