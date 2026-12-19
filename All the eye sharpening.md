# Eye and Portrait Sharpening in Photoshop

Use sharpening selectively to bring out the eyes, eyelashes, hair, jewelry, and clothing details without making smooth skin or a clean background look harsh. Work on a Smart Object or a duplicate layer so you can adjust or remove the effect later.

## 1. Camera Raw Sharpening (Recommended Starting Point)

1. Select your image layer and choose **Filter > Camera Raw Filter**.
2. Open the **Detail** panel and start with:
   - **Sharpening:** 30–50
   - **Radius:** 1.0
   - **Detail:** 25
3. Hold **Alt** (Windows) or **Option** (Mac) while dragging **Masking** to around 60–75. In the black-and-white preview, white areas will be sharpened and black areas protected. Aim to keep smooth skin and the plain background mostly black while retaining detail in the eyes, lashes, hair, jewelry, and clothing.
4. Click **OK** and review the result at 100% zoom.

## 2. High Pass (Subtle, Selective Detail)

1. Duplicate the image layer and rename the copy **High Pass**. For a merged copy of all visible layers, press **Ctrl + Alt + Shift + E** (Windows) or **Cmd + Option + Shift + E** (Mac).
2. Convert the copy to a Smart Object.
3. Choose **Filter > Other > High Pass** and start with a **Radius** of 1.0–2.5 px. Stop when you can just see the edges of the eyes, hair, and fabric; avoid a strong, obvious outline.
4. Click **OK**, then set the layer's blend mode to **Soft Light** for a subtle effect or **Overlay** for a stronger one.
5. Add a layer mask, then press **Ctrl + I** (Windows) or **Cmd + I** (Mac) to make it black and hide the effect. Paint with a soft white brush over the eyes, eyebrows, lips, hair, and jewelry to reveal sharpening only where needed.

## 3. Unsharp Mask (Quick, Strong Edge Contrast)

1. Convert the image layer to a Smart Object, then choose **Filter > Sharpen > Unsharp Mask**.
2. For a high-resolution portrait, start with:
   - **Amount:** 50–100%
   - **Radius:** 0.8–1.5 px
   - **Threshold:** 3–6 levels
3. Click **OK** and inspect the image at 100%. If the effect is too strong, adjust the Smart Filter settings or its blending options. Threshold can help protect smooth areas, but check the skin and background for unwanted texture.

## 4. Smart Sharpen (More Control over Blur)

1. Convert the image layer to a Smart Object, then choose **Filter > Sharpen > Smart Sharpen**.
2. Start with **Amount** at 60–120%, **Radius** at 1.0–1.5 px, and **Reduce Noise** at 5–10%.
3. Set **Remove** to **Lens Blur** for general portrait sharpening. Choose **Motion Blur** only when there is actual camera or subject movement, and adjust its direction if needed.
4. Click **OK** and check for exaggerated texture or halos, especially on skin and clothing.

## 5. Camera Raw Texture and Clarity (Local Contrast)

In **Filter > Camera Raw Filter**, try **Texture** at +5 to +15 and **Clarity** at +3 to +8. These controls are not traditional sharpening: they increase local contrast and can make pores, hair, and fabric folds more pronounced. Use them sparingly, and mask them away from areas where you want smooth skin.

## 6. Frequency Separation High-Frequency Layer

If you already use a frequency-separation workflow, duplicate the high-frequency layer to increase fine detail. Keep the duplicate's opacity low—around 20–50%—or add a mask and restrict the effect to details such as the eyes, hair, and jewelry. Check that the added texture still looks natural.

## 7. Sharpen Tool (Small Touch-Ups)

1. Work on a duplicate layer.
2. Select the **Sharpen Tool** (nested with the Blur and Smudge tools).
3. Enable **Protect Detail** and set **Strength** to around 15–25%.
4. Use short, light strokes on the irises, catchlights, eyelashes, and lip line. Avoid brushing over broad areas of skin or the background.

## 8. Output Sharpening for Web or Social Media

1. Finish your edits, then resize the image to the required dimensions using **Image > Image Size**.
2. If available, choose **Bicubic Sharper (reduction)** from the resampling options when reducing the image.
3. Review the resized image at 100% zoom. Apply a small amount of additional sharpening only if it looks soft, then export using **File > Export**.

## Suggested Combination

Start with Camera Raw sharpening and masking to protect smooth skin and the background. If needed, add a restrained High Pass layer masked onto the eyes and jewelry. Review at 100% and reduce the effect if edges look harsh or skin texture appears unnatural.
