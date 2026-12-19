# Dodge and Burn After Skin Retouching

Skin retouching can sometimes make a portrait look flat, especially when blending has reduced important highlights and shadows. Dodge and burn helps restore shape and dimension by selectively brightening highlights and darkening shadows.

This guide uses Curves adjustment layers, so the effect remains editable.

## 1. Create the Dodge Layer

1. In the Layers panel, click **Create new fill or adjustment layer** and choose **Curves**.
2. Click near the middle of the Curves line and drag the point upward to brighten the image. Make the effect stronger than you want the final result to be; it will be revealed selectively through the mask.
3. Select the Curves layer mask and press **Ctrl + I** (Windows) or **Cmd + I** (Mac) to turn the white mask black. The adjustment is now hidden.
4. Rename the layer **Dodge**.

## 2. Create the Burn Layer

1. Add another **Curves** adjustment layer.
2. Click near the middle of the Curves line and drag the point downward to darken the image.
3. Select its white layer mask and press **Ctrl + I** (Windows) or **Cmd + I** (Mac) to turn the mask black and hide the adjustment.
4. Rename the layer **Burn**.

## 3. Group the Layers

Select both Curves layers and place them in a group named **Dodge and Burn**. Keeping the adjustments together makes it easy to compare the result or lower the overall effect.

## 4. Paint in the Dodge and Burn

1. Select the mask thumbnail on the **Dodge** layer.
2. Choose the **Brush Tool** (**B**) and a soft round brush with **Hardness** at 0%.
3. Set the foreground color to white. On a black mask, white reveals the adjustment; black hides it. Press **X** to switch between the two colors.
4. Start with a low brush **Opacity** and **Flow** (around 5–15%) and build the effect gradually. Paint with white over areas you want to brighten, such as existing highlights.
5. Select the mask on the **Burn** layer and paint with white over areas you want to darken, such as existing shadows.
6. Use short, controlled strokes and follow the natural contours of the face and subject. Avoid drawing obvious lines; the goal is subtle shaping, not painted stripes.

## 5. Refine and Review

- If a stroke is too strong, paint over it with black on the same mask or undo and repaint with lower opacity.
- To soften a mask further, select its thumbnail and adjust **Feather** in the **Properties** panel slightly. Avoid excessive feathering, which can make the effect spill into nearby areas.
- Toggle the **Dodge and Burn** group visibility to compare the image before and after.
- If either adjustment is too strong, lower that layer's opacity. Keep checking that the image still looks natural at normal viewing size.

The finished dodge-and-burn should restore dimension while preserving the portrait's natural highlights, shadows, and skin texture.
