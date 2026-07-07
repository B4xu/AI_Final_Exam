# User Manual — Adding a Komodo Dragon with ChatGPT

**Tool used:** [ChatGPT](https://chat.openai.com) (OpenAI)  
**Task:** Add a Komodo dragon to the template landscape photo  
**Author:** Irakli Tavadze

---

## Overview

This manual walks through signing up for ChatGPT and using its built-in image generation / editing feature (DALL·E) to add a Komodo dragon to the provided template picture.

---

## Step 1 — Download the template picture

1. Open the template URL in your browser:  
   `https://max.ge/ai2026/final/picture-template.jpeg`
2. Right-click the image and choose **Save image as…**
3. Save it as `picture-template.jpeg` on your computer.

**Original template:**

![](../images/picture-template.jpeg)

---

## Step 2 — Sign up for ChatGPT

1. Go to [https://chat.openai.com](https://chat.openai.com).
2. Click **Sign up**.
3. Create an account using one of the available methods:
   - Email address + password
   - Continue with Google
   - Continue with Microsoft
4. Verify your email if prompted.
5. Complete the onboarding screens (name, intended use, etc.).
6. Choose a plan — the **Free** tier is sufficient for basic image generation; **Plus** offers faster access and more generations.

---

## Step 3 — Open a new chat and attach the image

1. After logging in, click **New chat** in the left sidebar.
2. Click the **paperclip / attachment** icon (or drag-and-drop the image into the chat box).
3. Select `picture-template.jpeg` from your computer.
4. Wait until the thumbnail appears in the message area.

**Screenshot — attaching the image and writing the prompt:**

![](manual-chatgpt-prompt.png)

---

## Step 4 — Write a clear prompt

Type a descriptive prompt in the message box. Example:

> Add a large, realistic Komodo dragon sitting naturally on the green hillside among the grazing cows. Keep the shepherd, dog, mountains, and sea unchanged. Match the warm golden-hour lighting and make the dragon blend seamlessly into the pastoral scene.

Tips for a good result:

- Mention **what to keep** (shepherd, landscape, lighting).
- Mention **where** to place the object (hillside, near cows).
- Ask for **photorealistic** or **natural** blending.

Press **Enter** or click **Send**.

---

## Step 5 — Review and download the result

1. ChatGPT generates an edited image (this may take 10–30 seconds).
2. Review the output. If needed, reply with refinements, e.g.:
   - *"Make the dragon slightly smaller."*
   - *"Move it closer to the cows."*
3. When satisfied, click the generated image to open it full-size.
4. Click **Download** (or right-click → Save image as…).
5. Save the file as `komodo-dragon-result.png`.

**Screenshot — side-by-side result in the ChatGPT interface:**

![](manual-chatgpt-result.png)

---

## Step 6 — Insert the image in your answer file

Add the final image to `answer.md` using standard Markdown syntax:

```markdown
![](images/komodo-dragon-result.png)
```

---

## Final result

**Before (template):**

![](../images/picture-template.jpeg)

**After (Komodo dragon added):**

![](../images/komodo-dragon-result.png)

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| No image upload button | Make sure you are logged in; try refreshing the page |
| "Unable to generate image" | Rephrase the prompt; avoid copyrighted characters |
| Dragon looks unrealistic | Add "photorealistic" and "match the lighting" to your prompt |
| Free tier limit reached | Wait a few hours or upgrade to Plus |

---

## Summary

1. Download the template image  
2. Sign up / log in to ChatGPT  
3. Attach the image in a new chat  
4. Write a detailed prompt to add the Komodo dragon  
5. Download the generated result  
6. Insert it in `answer.md` with `![](image.png)` syntax
