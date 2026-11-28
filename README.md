# Cyber Shield – AI & Online Safety Awareness

The slide deck and activities for both sessions, all in one web page. You can run it on GitHub Pages.

## Run it on GitHub Pages
1. Create a new **public** repository on GitHub, for example `cyber-shield`.
2. Upload everything in this folder (`index.html`, `images/`, `audio/` and `README.md`), keeping the folders as they are.
3. In the repository, go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then select `main` and `/ (root)`, and click **Save**.
4. After a minute or two, your slides will be live at `https://<your-username>.github.io/cyber-shield/`.

You can also open `index.html` directly in Chrome or Edge to present offline. If you do, the fonts will fall back to system fonts.

## Presenting
| Key | Action |
|---|---|
| → / Space / PageDown | Next slide |
| ← / PageUp | Previous slide |
| F | Full screen |
| M | Jump-to-section menu |
| Home / End | First / last slide |

A clicker or presenter remote works too, because it sends PageUp/PageDown.

## Running order (56 slides)
1. Programme title + agenda
2. **Session 1 – Talk:** AI: Amazing but Tricky
3. **Activity 1 – AI or Real?**: instructions, 20 photos (10 AI, 10 real) with click-to-reveal answers, clues and a class score, then a results slide
4. **Activity 2 – Emoji Cyber Challenge**: title + instructions (bring your own emoji clue cards)
5. **Activity 3 – Real Voice or AI Voice?**: title, scenario, two voice clips + reveal, discussion questions, answers
6. **Break** with a 15-minute countdown
7. **Session 2 – Talk:** Staying Safe Online
8. **Activity 4 – Password Master**: title, instructions, live password strength tester
9. **Activity 5 – Stranger Danger: Human Traffic Light**: title + instructions
10. **Activity 6 – Cyber Safety Escape Challenge**: title + instructions
11. **Project Closing**: key lessons, Cyber Shield Pledge, thank-you slide

Every instruction slide has a built-in timer (Start / Pause / Reset / +1 min) that beeps when time is up.

## Editing
Everything you're likely to change is at the top of the `<script>` in `index.html`:
- `EVENT`: title, subtitle, date, venue, organiser (leave a field `""` to hide it)
- `PHOTOS`: the answer and clue for each `images/imgNN.jpg`
- `VOICE_SCRIPT` / `VOICES`: Activity 3 audio

To use your own photos, replace `images/img01.jpg` … `img20.jpg` and update `ai: true/false` and the clue in `PHOTOS`. Keep the file names neutral so nobody can guess the answer from the name.

## Image credits (Activity 1)
AI-generated: sample outputs from DiT (Meta AI Research, facebookresearch/DiT), StyleGAN (NVIDIA, NVlabs/stylegan, CC BY-NC 4.0) and FLUX.1 (Black Forest Labs, black-forest-labs/flux).
Real photos: standard test images from OpenCV samples, imageio and matplotlib (including the NASA portrait of Eileen Collins and the US Navy portrait of Grace Hopper).
Used here for non-commercial educational purposes.
