# Innovation in Medicine — TriaSync ER Device & Launch Film Lab

מדריך סטודנטים אינטראקטיבי בעברית ותיק פרויקט מלא לקורס **חדשנות ברפואה (Innovation in Medicine)**: כיצד הופכים רעיון למכשור רפואי, רנדרים מ-Blender וסרטוני Veo לסרטון השקה מלא באיכות 1080p באמצעות סוכני AI, ElevenLabs, FFmpeg ו-HyperFrames.

🌐 **אתר הקורס האינטראקטיבי לסטודנטים (GitHub Pages):**
https://chlodomer.github.io/Innovation-in-Medicine/

---

## מה נמצא במאגר (Repository Contents)

- [`index.html`](index.html) — אתר ההדרכה הדינמי והאינטראקטיבי בעברית (RTL) הפרוס ב-GitHub Pages.
- [`triasync_launch_video.mp4`](triasync_launch_video.mp4) — סרטון ההשקה הסופי (1920×1080, 30 fps, 56.5 שניות) עם קריינות ומוזיקה מ-ElevenLabs ווידאו מוחלק ב-Optical Flow.
- [`video_script.md`](video_script.md) — תסריט ההפקה המלא לפי זמנים (AV Script).
- [`branding/`](branding/) — מיתוג **TriaSync** (לוגו בהיר, כרטיס סיום כהה ו-SVGs וקטוריים).
- [`triasync_video/`](triasync_video/) — פרויקט ה-HyperFrames העריך במלואו (סצנות HTML/CSS/GSAP, קריינות ומוזיקה).
- [`blender_render/`](blender_render/) — קבצי ה-`.blend`, טקסטורות ממשק ומעגל מודפס, רנדרים תלת-ממדיים ואנימציות 360° + Explode.
- `gemini_generated_video_*.mp4` — סרטוני המקור מ-Veo ששימשו כחומרי גלם.

---

## הרצה מקומית (Local Preview)

```bash
git clone https://github.com/Chlodomer/Innovation-in-Medicine.git
cd Innovation-in-Medicine
python3 -m http.server 8000
# פתחו בדפדפן: http://localhost:8000
```
