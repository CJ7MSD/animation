# Free tools: complete setup guide

A practical collection of free tools for creating animated videos on an ordinary computer. Blender, FFmpeg, uv, Kokoro and Whisper handle 3D, rendering, voice and timing. Online image generators and free sound libraries provide additional creative assets.

**Important:** Some tools run locally; others run in a web browser and need an internet connection. Free-plan limits, queues and terms can change.

## At a glance

| Tool | Purpose | Runs where |
|---|---|---|
| Blender | 3D scenes, animation and rendering | Your computer |
| FFmpeg | Combine images, video and audio | Your computer |
| uv | Install and run Python tools | Your computer |
| Kokoro | Text-to-speech narration | Your computer |
| Whisper | Speech recognition and word timestamps | Your computer |
| Gemini, Bing Image Creator, Adobe Firefly | Generate images from text and/or edit images | Online |
| Hugging Face FLUX Spaces | Try open image-generation models | Online demo; queues and limits apply |
| Mixkit, Pixabay | Music and sound effects | Online libraries |
| Microsoft TRELLIS | Generate 3D assets from images | GPU-intensive; not suitable for every computer |

## Before you start

- **Windows:** use PowerShell or Command Prompt. The Windows commands below use `winget` where available.
- **Mac:** install Homebrew first: https://brew.sh
- **Linux:** the commands below use `apt` (Ubuntu/Debian).
- **Disk space:** allow several GB for the applications, Python environments and downloaded models. Voice and speech models need additional space.
- **Internet:** required for installation and first-time model downloads. Online image generators require an internet connection.

## 1. Blender — 3D animation and rendering

Official page: https://www.blender.org/download/

- Mac: `brew install --cask blender`
- Windows: `winget install BlenderFoundation.Blender`
- Linux: `sudo snap install blender --classic`

**Test:** `blender --version` should print Blender and a version number.

On Windows, open a new terminal after installation. If the command is not found, Blender may still open from the Start menu.

## 2. FFmpeg — video and sound processing

Official page: https://ffmpeg.org/download.html

- Mac: `brew install ffmpeg`
- Windows: `winget install Gyan.FFmpeg`
- Linux: `sudo apt install ffmpeg`

**Test:** `ffmpeg -version` should print the FFmpeg version.

## 3. uv — install and run Python tools

Official page: https://docs.astral.sh/uv/getting-started/installation/

- Mac and Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`
- Windows (PowerShell): `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`

**Test:** open a new terminal and run `uv --version`.

## 4. Kokoro — local text-to-speech narration

Project: https://github.com/hexgrad/kokoro

Kokoro creates narration audio on your computer. It needs the `espeak-ng` speech helper.

Install espeak-ng:

- Mac: `brew install espeak-ng`
- Linux: `sudo apt install espeak-ng`
- Windows: download and run the `.msi` installer from https://github.com/espeak-ng/espeak-ng/releases

Create a folder and a Python 3.12 environment:

```bash
mkdir drawnlab-voice
cd drawnlab-voice
uv venv --python 3.12
uv pip install "kokoro>=0.9.4" soundfile
```

Save this as `say.py` in that folder:

```python
from kokoro import KPipeline
import soundfile as sf

pipeline = KPipeline(lang_code="a")  # "a" = American English; "b" = British English
text = "This is my narrator. Every picture of the video will start on one of these words."

for i, (words, sounds, audio) in enumerate(pipeline(text, voice="af_heart")):
    filename = f"narration-{i}.wav"
    sf.write(filename, audio, 24000)
    print("saved", filename)
```

Run:

```bash
uv run python say.py
```

**Test:** it should save `narration-0.wav`. Play the file to hear the narration. The first run downloads the voice model (about 330 MB). Other voices and languages are listed on the Kokoro project page.

## 5. Whisper — speech recognition and word timestamps

Project: https://github.com/openai/whisper

Whisper needs FFmpeg (step 2). In the same `drawnlab-voice` folder, install it:

```bash
uv pip install -U openai-whisper
```

Create word-level timestamps from the narration:

```bash
uv run whisper narration-0.wav --model base.en --word_timestamps True --output_format json
```

**Test:** it should create `narration-0.json`. The word segments include `start` and `end` times in seconds. These timestamps can be used to synchronize animation and shots with the narration.

The first run downloads the speech model. `base.en` is a smaller English model; larger models may be more accurate but use more memory and run more slowly.

## 6. Image generation — create images from text

These are browser-based services, so you do **not** need a powerful graphics card on your computer. Free usage is limited and can change. Sign-in may be required.

### Google Gemini

https://gemini.google.com/

- Generate images from text prompts.
- Ask for changes to an image in a follow-up prompt.
- Useful for concept art, story references, backgrounds and visual ideas.
- Free access has usage limits; availability and limits can vary.

### Microsoft Bing Image Creator

https://www.bing.com/images/create

- Create images from written prompts.
- Uses a personal Microsoft account.
- Free fast-generation boosts and standard-speed use are subject to Microsoft's current limits and availability.

### Adobe Firefly

https://firefly.adobe.com/

- Generate images from text prompts and use image-editing features.
- Browser-based; no local GPU required.
- Free access uses limited generative credits. Check Adobe's current terms and the rights that apply to each feature before commercial use.

### Hugging Face image-generation demos (FLUX and other models)

https://huggingface.co/spaces

- Search for image-generation Spaces, including FLUX demos.
- Runs on hosted hardware when the Space is available; your computer does not need a strong GPU.
- Free demos may have queues, daily usage limits or become unavailable.
- Model licences and usage rights differ. Check the specific model and Space before using generated images commercially.

**Recommended starting point:** try Gemini or Bing Image Creator first. Use Firefly for its editing workflow, and Hugging Face Spaces when you want to experiment with different open models.

**For animation production:** generate reference images, locations, props and visual concepts. Keep character design, clothing, lighting and camera continuity consistent across all images. Generated images are 2D assets; they do not automatically become rigged 3D characters.

## 7. Free music and sound effects

### Mixkit

https://mixkit.co/free-sound-effects/

- Free sound effects and music downloads.
- Useful for ambience, impacts, transitions and background music.
- Check the current licence for each asset and the permitted use before publishing.

### Pixabay

https://pixabay.com/sound-effects/

- Sound effects and music resources.
- Useful for environmental ambience, footsteps, vehicles and cinematic effects.
- Check the current content licence and any restrictions for each download.

Keep a copy of the asset page or licence information for sounds used in published projects.

## 8. Microsoft TRELLIS — required image-to-3D generation

Project: https://github.com/microsoft/TRELLIS

**TRELLIS is a required part of this setup. Do not remove it, treat it as optional, or silently skip it.** Use it to generate 3D assets from reference images for the animation workflow.

### Hardware and installation route

TRELLIS is GPU-intensive and its supported environment requires a compatible NVIDIA GPU with sufficient VRAM and compatible software dependencies. A computer without a suitable dedicated NVIDIA GPU should not attempt to force a local installation that cannot run.

- **Suitable local NVIDIA GPU:** install and test TRELLIS locally using the official repository's current instructions and supported environment.
- **No suitable local GPU:** set up TRELLIS on a cloud GPU machine and connect to it from the animation project. Choose a provider only after checking current pricing, GPU availability, storage charges, privacy terms and session limits.
- Keep the local Blender, FFmpeg, uv, Kokoro and Whisper workflow on the user's computer where possible; use the remote GPU specifically for TRELLIS generation.

Official repository: https://github.com/microsoft/TRELLIS

**Completion requirement:** the setup is not complete until TRELLIS has been installed in a suitable local or cloud GPU environment and a small image-to-3D test has successfully generated an output. If setup fails, report the exact blocker and continue troubleshooting or prepare the cloud-GPU route; do not mark the tool as skipped or complete.

## 9. Zelva style skill — animation workflow and visual style

Skill ZIP: https://github.com/CJ7MSD/animation/blob/main/zelva-style-skill.zip  
Repository: https://github.com/CJ7MSD/animation

This is an additional animation skill package for your coding agent. The ZIP is hosted in the `CJ7MSD/animation` GitHub repository (22.4 MB). The GitHub file page does not expose the ZIP contents for preview, so the agent must inspect the downloaded archive before claiming what workflows or capabilities it contains.

**How to use it:**

1. Download `zelva-style-skill.zip` from the GitHub file page.
2. Extract it into your animation project's skills directory, following the folder structure already used by your coding agent.
3. Ask the agent to read the skill's `SKILL.md` and all referenced files before using it.
4. Have the agent explain the skill's requirements, dependencies and intended workflow.
5. Test it with one small scene before using it for a full animation.

**Instruction for your coding agent:**

> Add the Zelva style skill from https://github.com/CJ7MSD/animation/blob/main/zelva-style-skill.zip to this project. Download and inspect the ZIP first. Read its SKILL.md and every file it references. Preserve the archive's original folder structure and integrate it into the existing skills directory without overwriting other skills. Identify any required software, models, scripts or dependencies. Reuse the Blender, FFmpeg, uv, Kokoro and Whisper tools from this setup where the skill supports them. Do not assume the skill's capabilities from its filename; report what its files actually specify. Run a small test and report any missing dependencies or errors before using it in a full project.

## Suggested workflow

1. Write the story and narration.
2. Use Kokoro to create the voice audio, or use another narration recording.
3. Run Whisper to obtain word timestamps.
4. Create visual references with an online image generator if needed.
5. Build scenes, characters, props and animation in Blender.
6. Render image sequences or video from Blender.
7. Use FFmpeg to combine the rendered visuals, narration, music and sound effects.
8. Review the final video and check the licences for all external assets.

## Setup instruction for a coding agent

Give this file to your coding agent and use this instruction:

> Set up the tools in this guide one at a time. First inspect the operating system, available RAM, GPU, disk space and existing installations. Do not reinstall tools that already work. Install the local tools in dependency order, test each installation, and report the exact test result before moving to the next tool. Do not attempt to install browser-based image generators; explain how to access them online. TRELLIS is mandatory. Detect whether the computer has a compatible NVIDIA GPU. If it does, install and test TRELLIS locally. If it does not, configure a cloud GPU environment for TRELLIS instead. Never silently skip TRELLIS or report setup complete until an image-to-3D test succeeds. Do not silently continue after an error. Keep commands and project files organized in one clearly named workspace folder.

## Official project and resource links

- Blender: https://www.blender.org/download/
- FFmpeg: https://ffmpeg.org/download.html
- uv: https://docs.astral.sh/uv/
- Kokoro: https://github.com/hexgrad/kokoro
- Whisper: https://github.com/openai/whisper
- Gemini: https://gemini.google.com/
- Bing Image Creator: https://www.bing.com/images/create
- Adobe Firefly: https://firefly.adobe.com/
- Hugging Face Spaces: https://huggingface.co/spaces
- Mixkit: https://mixkit.co/free-sound-effects/
- Pixabay sound effects: https://pixabay.com/sound-effects/
- TRELLIS: https://github.com/microsoft/TRELLIS
- Zelva style skill: https://github.com/CJ7MSD/animation/blob/main/zelva-style-skill.zip
