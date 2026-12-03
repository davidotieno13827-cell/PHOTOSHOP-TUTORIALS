# Change Light Skin Tones to Darker Skin Tones in Photoshop

Skin tones commonly include reds, yellows, and oranges. This workflow uses adjustment layers to darken and refine those colors.

## Adjust the Reds

1. Add a **Selective Color** adjustment layer.
2. In the color channel menu, select **Reds**.
3. Move the **Cyan** slider to around **-7** and the **Magenta** slider to around **+11**. This shifts the skin tone toward red.

## Darken the Image with Black & White

1. Add a **Black & White** adjustment layer.
2. In the Preset menu, choose **High Contrast Blue Filter**. This darkens the image while keeping it black and white.
3. Change the layer's blend mode from **Normal** to **Multiply**.
4. Lower the layer's opacity to around **58%**. Adjust it to suit the image.

## Refine the Reds and Yellows

1. Add a **Hue/Saturation** adjustment layer.
2. In the channel menu, select **Reds** and lower **Lightness** to around **-36** to darken the reds and reduce orange tones in the skin.
3. Select **Yellows**. Lower **Lightness** to around **-25**, then reduce **Saturation** to around **-14**. Saturation controls the intensity of a color.
4. Add another **Black & White** adjustment layer and leave its preset at the default.
5. Change its blend mode to **Multiply** and lower the opacity to around **27%** to reduce the darkening effect.

At this point, you can stop if you are happy with the skin tone. To add more contrast and refine the colors, continue with the following steps.

## Refine the Color in Camera Raw

1. Create a stamp-visible layer by pressing **Ctrl+Alt+Shift+E**. This creates a merged layer of the visible edits while keeping the underlying layers.
2. With the new top layer selected, choose **Filter > Camera Raw Filter**.
3. Open the **Color Mixer**. Its controls include:
   - **Hue**, which changes a color's tone.
   - **Saturation**, which changes a color's intensity.
   - **Luminance**, which makes a color brighter or darker.
4. Under **Hue**, shift the oranges slightly toward red.
5. Under **Saturation**, reduce the oranges to around **-8**.
6. Under **Luminance**, lower the oranges to around **-38** to darken them. Click **OK** to apply the changes.

## Add a Cooling Filter and Organize the Layers

1. Add a **Photo Filter** adjustment layer.
2. In the Filter options, choose a cooling filter. Make sure **Preserve Luminosity** is checked.
3. If the image looks too blue, reduce the filter's **Density**.
4. Group the layers you created by holding **Ctrl** and selecting them, then dragging them to the group icon.
5. If the overall effect is too strong, lower the group's opacity to let more of the original skin tones show through.

## Mask the Effect from Other Areas

1. If the grading changes the color of an area that should remain unaffected, such as clothing, select the group's layer mask.
2. Choose the **Brush Tool** and use a **Soft Round** brush with **Hardness** at **0%**, **Mode** set to **Normal**, **Opacity** at **100%**, and **Flow** at **100%**. Make sure black and white are set as the foreground and background colors.
3. Paint with black on the mask over the clothing or other areas to hide the color-grading effect there.
4. If you make a mistake, switch the foreground color to white and paint over the area to reveal the effect again.

On layer masks, black hides the effect and white reveals it.
