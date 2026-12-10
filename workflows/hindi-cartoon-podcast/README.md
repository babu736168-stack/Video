# Hindi cartoon podcast video – reusable workflow

This is a saved recipe for short, funny Hindi cartoon videos (podcast-style, two characters).
In any future chat, say: **"Use workflows/hindi-cartoon-podcast in babu736168-stack/Video"**
and paste a new story in the template below.

## Pipeline (what the chat does, step by step)

1. **Pictures (Hugging Face)** – make one still image per scene with a FLUX image model.
   Copy the same character description into every prompt so the characters look the same each time.
2. **Clips (Hugging Face)** – animate each scene image into a 5-second clip with an image-to-video model.
3. **Hindi voice-over** – generate each line separately (ElevenLabs or AI Awaaz, Hindi voice;
   Chintu slow and sleepy, Bantu fast and excited). Also check the free Hindi voice in `voiceover_app/`.
4. **Lip-sync** – match the mouth movements to the line being spoken.
   Rules from the last run:
   - Only the speaking character's mouth moves. Never make both faces talk at once.
   - If both characters laugh in the audio, both must laugh on screen.
   - No double faces or warped faces. Re-make that clip if you see any.
5. **Hindi text** – install a Devanagari font (e.g. Noto Sans Devanagari) before writing Hindi text on images.
6. **Thumbnail** – one image with big, bold Hindi text at the top.
7. **Join** – put the clips, voice and background music together with ffmpeg and export a 1080p MP4.
8. **Save** – push the finished video and thumbnail to this repository on the working branch.

## Template (fill in and paste)

```
Make a short funny cartoon video using Hugging Face (one clip for each scene, then a thumbnail image).

CHARACTERS (keep them looking the same in every scene):
- <Name 1>: <age, body, hair, eyes, clothes, prop>
- <Name 2>: <age, body, hair, glasses, clothes, expression>
- Style: bright 3D Pixar-style cartoon, warm colours, <location>.

SCENE 1 (5 sec): <shot type>. <what happens>. <camera move>.
SCENE 2 (5 sec): ...
SCENE 3 (5 sec): ...
SCENE 4 (5 sec): <funny ending>.

THUMBNAIL IMAGE: <description>. Big bold Hindi text at the top: "<text>"

HINDI VOICE-OVER (<Name 1> <voice style>, <Name 2> <voice style>):
<Name>: <line>
<Name>: <line>
```

## Example: "10 दिन से सोया नहीं!" (Chintu & Bantu)

See [example-chintu-bantu.md](example-chintu-bantu.md).
