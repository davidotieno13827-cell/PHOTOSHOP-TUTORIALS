# Copying and Refining Skin Retouching in Photoshop

This technique transfers the color and tonal values of a well-retouched reference skin sample to another portrait. It also uses masks and Photoshop actions to control the result and prevent the adjustment from affecting the eyes, teeth, hair, clothing, or background.

## What You Need

- A reference image with attractive, natural-looking skin tones
- The original portrait that you want to edit
- The **Rectangular Marquee Tool**
- The **Move Tool**
- The **Brush Tool**
- A **Curves** adjustment layer
- Optional Photoshop actions for shadow and brightness adjustments

## Step 1: Copy the Reference Skin

1. Open the reference image and select the **Rectangular Marquee Tool**.
2. Draw a selection around an area of the model's face that contains clear, representative skin.
3. Right-click the selection and choose **Copy**, or press **Ctrl+C**.
4. Select the **Move Tool**, then drag the copied area onto the original portrait.

The copied image will appear as a new layer above the Background. Keep this layer visible while you sample skin tones, and hide or remove it later if it is no longer needed.

## Step 2: Add a Curves Adjustment

1. Open the **Adjustments** panel and choose **Curves**.
2. Place the Curves adjustment layer between the Background and the newly pasted layer.
3. Open the Curves **Properties** panel if it is not already visible.

Using a Curves adjustment rather than a direct color fill helps Photoshop match the reference image's highlights, midtones, and shadows.

## Step 3: Match the Brightest Skin Tone

1. In the Curves Properties panel, select the **Targeted Adjustment Tool** for highlights.
2. Double-click the **Point Color Sampler** or the corresponding highlights picker.
3. In the color sampler window, choose the reference image.
4. Click the brightest but still natural-looking area of skin on the reference image.
5. Click **OK**.
6. If Photoshop asks whether to make the selected color the new target color, choose **No**.
7. Switch to the original portrait and click the brightest area of the model's skin.

Repeat this process with the corresponding areas of each image to establish an accurate tonal match.

## Step 4: Match the Midtone Skin Tone

1. In the Curves Properties panel, double-click the **Midtones** color sampler.
2. Select a representative midtone area of skin on the reference image.
3. Click **OK**, then click **No** if Photoshop offers to add the sampled color as a target.
4. Switch to the original portrait.
5. Click a representative midtone area of the model's skin.

## Step 5: Match the Darkest Skin Tone

1. In the Curves Properties panel, double-click the **Blacks** or **Shadows** color sampler.
2. On the reference image, click the darkest natural skin tone that should be matched.
3. Click **OK**, then click **No** if a confirmation box appears.
4. Switch to the original portrait and click the darkest area of the model's skin that should receive the adjustment.

Avoid sampling deep shadows, hair, facial hair, or areas that do not represent healthy skin.

## Step 6: Limit the Adjustment to the Skin

The Curves adjustment is initially likely to affect areas outside the skin. Use its mask to remove the effect from the rest of the image.

1. Select the Curves adjustment layer's mask.
2. Select the **Brush Tool**.
3. Set **Opacity** and **Flow** to 100%.
4. Set the foreground color to black.
5. Paint over areas that should not receive the adjustment, such as the background, hair, clothing, eyes, teeth, and lips.

If the adjustment is applied too broadly, continue painting over the affected area until only the intended skin remains visible.

## Step 7: Create a Shadow Pop

Use an action or an equivalent tonal adjustment to increase detail in the subject's shadows.

1. Open the **Actions** panel.
2. If necessary, click the panel menu and switch to **Button Mode**.
3. Run the action named **Shadow Pop**, or use the intended shadow-enhancement action.
4. If the action opens an adjustment dialog, hold **Alt** and drag a side of the slider or transition control to split it.
5. Move the appropriate control to adjust the transition between the shadows and highlights.
6. Click **OK**.

Keeping the transition broad generally produces a smoother, more natural result. If the action creates a layer mask, inspect it carefully and adjust it with a brush if needed.

## Step 8: Add Detail to the Skin

1. Select the **Brush Tool**.
2. Make sure the adjustment layer's mask is selected.
3. Set the foreground color to white.
4. Paint over the face and other skin areas that need the effect.

Painting with black removes the effect, while painting with white restores it. This makes it easy to refine the mask as you work.

## Step 9: Adjust the Effect Strength

1. Select the adjustment or action-generated layer.
2. Reduce its **Opacity** if the change is too strong.
3. Zoom in and compare the skin with the rest of the portrait.
4. Continue refining the mask until the tonal change looks natural and remains confined to the skin.

## Step 10: Brighten the Eyes and Teeth

1. Run your **Eyes and Teeth Brightening** action, or create a separate adjustment for the same purpose.
2. Select the adjustment's mask.
3. Set the foreground color to white if the mask is black.
4. Paint gently over the eyes and teeth.
5. Keep the effect subtle and avoid brightening the sclera or teeth until they appear unnaturally white.

Finally, toggle the adjustment layers on and off to check the before-and-after view. If the copied skin tones look flat or mismatched, revisit the three Curves color samples and use more representative skin areas.
