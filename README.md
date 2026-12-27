<!-- SECOURSES:START -->
<div align="center">

# Incantations Extension: Perturbed Attention for Automatic1111

**Adds Perturbed Attention Guidance and other sampling methods to the Automatic1111 Web UI, for better hands, more detail and images that follow the prompt more closely.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=lMQ7DIPmrfI"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the SECourses 1-click installers, files and updates from Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [v0xie/sd-webui-incantations](https://github.com/v0xie/sd-webui-incantations)

This extension by v0xie brings several research methods to Stable Diffusion 1.5 and SDXL. The best known one, Perturbed Attention Guidance (PAG), works with or instead of the usual CFG scale.

SECourses made a full video tutorial for it in April 2024 and added the link to this fork. The original text says that the extension does not work in Forge, so use it with Automatic1111.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=lMQ7DIPmrfI"><img src="https://img.youtube.com/vi/lMQ7DIPmrfI/maxresdefault.jpg" width="100%" alt="Better Hands and Details in Stable Diffusion With 1 Free Extension: PAG in Automatic1111 (2024)"></a><br><a href="https://www.youtube.com/watch?v=lMQ7DIPmrfI"><b>Better Hands and Details in Stable Diffusion With 1 Free Extension: PAG in Automatic1111 (2024)</b></a><br><a href="https://furkangozukara.com/videos/better-hands-and-details-in-stable-diffusion-with-1-free-extension/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [Stable Diffusion Tutorials, Automatic1111 Web UI & Google Colab Guides, DreamBooth, Textual Inversion / Embedding, LoRA, AI Upscaling, Video to Anime](https://furkangozukara.com/playlists/stable-diffusion-tutorials-automatic1111-web-ui-google-colab-guides/): Stable Diffusion Tutorials - Automatic1111 and Google Colab Guides - DreamBooth Training - Textual Inversion - Text Embedding - LoRA Training - AI Upscaling -.
- [AI Image Generation and Editing Apps](https://furkangozukara.com/topics/ai-image/): Text-to-image and image editing apps and guides: Qwen Image, FLUX, HiDream, SANA, Forge, Automatic1111, InstantID, IC-Light, background removal and more.

## 🧩 Related SECourses apps and posts

- **[Automatic1111 SD Web UI 1-Click Installer: SDXL, ControlNet, xFormers](https://www.patreon.com/posts/86307255)**: Automatic1111 SD Web UI 1-click installer V13 for Windows, RunPod and Massed Compute with ADetailer, ControlNet, Deforum and xFormers, tested on an RTX 5090. ([guide](https://furkangozukara.com/apps/automatic1111-sd-web-ui-1-click-installer-sdxl-controlnet-xformers/))
- **[Stable Diffusion WebUI Forge Classic: 1-Click Maintained Automatic1111](https://www.patreon.com/posts/138680643)**: Forge Classic is the up-to-date, maintained Automatic1111 Web UI; its smart launcher adds GPU-specific optimization flags automatically. ([guide](https://furkangozukara.com/apps/stable-diffusion-webui-forge-classic-1-click-maintained-automatic1111/))

## ❓ Questions and answers

**What does Perturbed Attention Guidance do?**

It compares the normal result with one whose attention is disturbed on purpose and moves away from the worse one, which often gives cleaner shapes and details.

**How do I use the Incantations extension?**

Add it in the Extensions tab of Automatic1111 with the address of the original project, then follow the [video tutorial](https://www.youtube.com/watch?v=lMQ7DIPmrfI).

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# sd-webui-incantations
This extension implements multiple novel algorithms that enhance image quality, prompt following, and more.

## COMPATIBILITY NOTICE:
####  Currently incompatible with stable-diffusion-webui-forge https://github.com/lllyasviel/stable-diffusion-webui-forge
May conflict with extensions that modify the CFGDenoiser

---
## Perturbed Attention Guidance
https://arxiv.org/abs/2403.17377  
An alternative/complementary method to CFG (Classifier-Free Guidance) that increases sampling quality.

#### Controls
* **PAG Scale**: Controls the intensity of effect of PAG on the generated image.  

#### Results
Prompt: "a puppy and a kitten on the moon"
- SD 1.5  
![image](./images/xyz_grid-3040-1-a%20puppy%20and%20a%20kitten%20on%20the%20moon.png)

- SD XL  
![image](./images/xyz_grid-3041-1-a%20puppy%20and%20a%20kitten%20on%20the%20moon.jpg)

#### Also check out the paper authors' official project page:
- https://ku-cvlab.github.io/Perturbed-Attention-Guidance/

---
## Multi-Concept T2I-Zero / Attention Regulation
Implements Corrections by Similarities and Cross-Token Non-Maximum Suppression from https://arxiv.org/abs/2310.07419

Also implements some methods from "Enhancing Semantic Fidelity in Text-to-Image Synthesis: Attention Regulation in Diffusion Models" https://arxiv.org/abs/2403.06381

#### Corrections by Similarities
Reduces the contribution of tokens on far away or conceptually unrelated tokens.

#### Cross-Token Non-Maximum Suppression
Attempts to reduces the mixing of features of unrelated concepts.

#### Controls:
* **Step End**: After this step, the effect of both CbS and CTNMS ends.
* **Correction by Similarities Window Size**: The number of adjacent tokens on both sides that can influence each token
* **CbS Score Threshold**: Tokens with similarity below this threshold have their effect reduced
* **CbS Correction Strength**: How much the Correction by Similarities effects the image.
* **Alpha for Cross-Token Non-Maximum Suppression**: Controls how much effect the attention maps of CTNMS affects the image.
* **EMA Smoothing Factor**: Smooths the results based on the average of the results of the previous steps. 0 is disabled.

#### Known Issues:
Can error out with image dimensions which are not a multiple of 64

#### Results:
Prompt: "A photo of a lion and a grizzly bear and a tiger in the woods"  
SD XL  
![image](./images/xyz_grid-2660-1590472902-A%20photo%20of%20a%20lion%20and%20a%20grizzly%20bear%20and%20a%20tiger%20in%20the%20woods.jpg)  

#### Also check out the paper authors' official project pages:
- https://multi-concept-t2i-zero.github.io/ 
- https://github.com/YaNgZhAnG-V5/attention_regulation

---
### Seek for Incantations
An incomplete implementation of a "prompt-upsampling" method from https://arxiv.org/abs/2401.06345  
Generates an image following the prompt, then uses CLIP text/image similarity to add on to the prompt and generate a new image.  

#### Controls:
* **Append Generated Caption**: If true, will append an additional interrogated caption to the prompt. For Deepbooru Interrogate, recommend disabling.
* **Deepbooru Interrogate**: Uses Deepbooru to interrogate instead of CLIP.
* **Delimiter**: The word to separate the original prompt and the generated prompt. Recommend trying BREAK, AND, NOT, etc.
* **Word Replacement**: The word/token to replace dissimilar words with.
* **Gamma**: Replaces words below this level of similarity with the Word Replacement.

For example, if your prompt is "a blue dog", delimiter is "BREAK", and word replacement is "-", and the level of similarity of the word "blue" in the generated image is below gamma, then the new prompt will be "a blue dog BREAK a - dog"

A WIP implementation of the "prompt optimization" methods are available in branch ["s4a-dev2"](https://github.com/v0xie/sd-webui-incantations/tree/s4a-dev2)


#### Results:
SD XL  
* Original Prompt: cinematic 4K photo of a dog riding a bus and eating cake and wearing headphones  
* Modified Prompt: cinematic 4K photo of a dog riding a bus and eating cake and wearing headphones BREAK - - - - - dog - - bus - - - - - -
![image](./images/xyz_grid-2652-1419902843-cinematic%204K%20photo%20of%20a%20dog%20riding%20a%20bus%20and%20eating%20cake%20and%20wearing%20headphones.png)

---

### Issues / Pull Requests are welcome!
---

### Tutorial

[**Improve Stable Diffusion Prompt Following & Image Quality Significantly With Incantations Extension**](https://youtu.be/lMQ7DIPmrfI)

[![image](https://cdn-uploads.huggingface.co/production/uploads/6345bd89fe134dfd7a0dba40/TzuZWTiHAc3wTxh3PwGL5.png)](https://youtu.be/lMQ7DIPmrfI)

## Also check out:

* **Characteristic Guidance**: Awesome enhancements for sampling at high CFG levels [https://github.com/scraed/CharacteristicGuidanceWebUI](https://github.com/scraed/CharacteristicGuidanceWebUI) 

* **A1111-SD-WebUI-DTG**: Awesome prompt upsampling method for booru trained anime models [https://github.com/KohakuBlueleaf/z-a1111-sd-webui-dtg](https://github.com/KohakuBlueleaf/z-a1111-sd-webui-dtg)

* **CADS**: Diversify your generated images [https://github.com/v0xie/sd-webui-cads](https://github.com/v0xie/sd-webui-cads)  

* **Semantic Guidance**:  [https://github.com/v0xie/sd-webui-semantic-guidance](https://github.com/v0xie/sd-webui-semantic-guidance)  

* **Agent Attention**: Faster image generation and improved image quality with Agent Attention [https://github.com/v0xie/sd-webui-agentattention](https://github.com/v0xie/sd-webui-agentattention)

--- 

### Credits
- The authors of the papers for their methods:  

      @misc{yu2024seek,
       title={Seek for Incantations: Towards Accurate Text-to-Image Diffusion Synthesis through Prompt Engineering}, 
       author={Chang Yu and Junran Peng and Xiangyu Zhu and Zhaoxiang Zhang and Qi Tian and Zhen Lei},
       year={2024},
       eprint={2401.06345},
       archivePrefix={arXiv},
       primaryClass={cs.CV}
      }

      @misc{tunanyan2023multiconcept,
       title={Multi-Concept T2I-Zero: Tweaking Only The Text Embeddings and Nothing Else}, 
       author={Hazarapet Tunanyan and Dejia Xu and Shant Navasardyan and Zhangyang Wang and Humphrey Shi},
       year={2023},
       eprint={2310.07419},
       archivePrefix={arXiv},
       primaryClass={cs.CV}
      }

      @misc{ahn2024selfrectifying,
       title={Self-Rectifying Diffusion Sampling with Perturbed-Attention Guidance}, 
       author={Donghoon Ahn and Hyoungwon Cho and Jaewon Min and Wooseok Jang and Jungwoo Kim and SeonHwa Kim and Hyun Hee Park and Kyong Hwan Jin and Seungryong Kim},
       year={2024},
       eprint={2403.17377},
       archivePrefix={arXiv},
       primaryClass={cs.CV}
      }

      @misc{zhang2024enhancing,
      title={Enhancing Semantic Fidelity in Text-to-Image Synthesis: Attention Regulation in Diffusion Models},
      author={Yang Zhang and Teoh Tze Tzun and Lim Wei Hern and Tiviatis Sim and Kenji Kawaguchi},
      year={2024},
      eprint={2403.06381},
      archivePrefix={arXiv},
      primaryClass={cs.CV}
      }


- Hard Prompts Made Easy (https://github.com/YuxinWenRick/hard-prompts-made-easy)

- @udon-universe's extension templates (https://github.com/udon-universe/stable-diffusion-webui-extension-templates)
---

