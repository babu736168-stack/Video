# Manual prompts for Google Flow (Chintu & Bantu)

Make these by hand in Flow, download them, and upload the files to the chat with these exact names.
The chat then joins them, fixes the sound and adds the thumbnail text.

## Step 1 – Character pictures (make once, reuse as "ingredients")

**chintu.png**
> 3D Pixar-style cartoon character, full body, plain light background. Chintu: thin Indian young man about 25, messy black hair, very sleepy half-closed red eyes, dark circles, wrinkled yellow T-shirt, blue jeans, holding a white cup of chai. Bright warm colours, soft lighting.

**bantu.png**
> 3D Pixar-style cartoon character, full body, plain light background. Bantu: chubby Indian young man about 25, neat side-parted black hair, round glasses, blue checked shirt, very expressive cheerful face. Bright warm colours, soft lighting.

**studio.png**
> 3D Pixar-style cartoon cosy podcast studio, wooden table with two microphones, two chairs, warm fairy lights on the wall behind, bright warm colours, no people.

## Step 2 – Video clips (Flow makes 8 sec per clip; 4 clips = about 32 sec in total. Each, 16:9; add chintu.png + bantu.png + studio.png as ingredients)

Every clip prompt ends with the same line, so all four look alike:
`3D Pixar-style cartoon, cosy podcast studio with fairy lights, two microphones on a wooden table. Only the character who is speaking moves his lips. No other dialogue, no subtitles, no music.`

**scene1.mp4**
> Medium shot. Chintu and Bantu sit at the podcast table. Bantu turns to Chintu, worried, and says in Hindi, fast and excited: "अरे चिंटू, तेरी आँखें इतनी लाल क्यों हैं?" Chintu sits slumped, yawning, eyes half-closed, holding chai, and stays silent. Slow camera push-in. 3D Pixar-style cartoon, cosy podcast studio with fairy lights, two microphones on a wooden table. Only the character who is speaking moves his lips. No other dialogue, no subtitles, no music.

**scene2.mp4**
> Close-up of Chintu. He answers slowly in a sleepy, tired Hindi voice: "दस दिन से सोया नहीं हूँ।" Then close-up of Bantu: his eyes go wide, his jaw drops, he leans back and says fast in Hindi: "बाप रे! दस दिन? क्यों?" 3D Pixar-style cartoon, cosy podcast studio with fairy lights, two microphones on a wooden table. Only the character who is speaking moves his lips. No other dialogue, no subtitles, no music.

**scene3.mp4**
> Close-up of Chintu. He calmly sips chai, nods seriously as if saying something very wise, and says slowly in a sleepy Hindi voice: "क्योंकि दस दिन लगातार सोना... तो बहुत ज़्यादा हो जाता।" His eyes stay half-closed. 3D Pixar-style cartoon, cosy podcast studio with fairy lights, two microphones on a wooden table. Only the character who is speaking moves his lips. No other dialogue, no subtitles, no music.

**scene4.mp4**
> Wide shot. Bantu slowly facepalms and sighs in Hindi: "हे भगवान..." Chintu falls asleep with his head on the table next to the microphone, gentle snoring, small "Zzz" letters float up. Both stay in frame. Funny ending. 3D Pixar-style cartoon, cosy podcast studio with fairy lights, two microphones on a wooden table. Only the character who is speaking moves his lips. No other dialogue, no subtitles, no music.

## Step 3 – Thumbnail

**thumbnail.png** (16:9)
> 3D Pixar-style cartoon, two Indian friends at a podcast table with fairy lights. Chintu (thin, messy hair, very sleepy red eyes, dark circles, holding chai) and Bantu (chubby, round glasses, blue checked shirt) facepalming. Bright colours, funny exaggerated expressions, empty space at the top for text. No text.

(The chat adds the Hindi text "10 दिन से सोया नहीं!", because image tools often spell Hindi wrong.)

## Tips
- If the lips don't match or a face doubles, generate that clip again. Don't fix it later.
- If Hindi speech comes out wrong, delete the dialogue from the prompt and write "silent, no speech". The chat will then add the voice and lip-sync.

## Length
- Flow (Veo) makes one clip of up to 8 seconds per generation. Fit about 15–20 Hindi words of speech in one clip.
- 4 clips = about 32 seconds. For a longer video, add more scenes, or use Extend in Flow's Scenebuilder.
- Pictures (Step 1 and the thumbnail) are single images.
