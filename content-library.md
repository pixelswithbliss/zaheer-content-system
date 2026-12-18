# Content Library

Inventory of produced content — raw footage, edits, posts. Track status per piece.

| Date | Type | Title/Desc | Status | Link |
|------|------|-----------|--------|------|

# 2026-12-18

## TOPIC 1 — A hacker pulled Sony's "proof it's real" signing key out of an A7 IV, with Claude's help

### What Happened
Security researcher David Buchanan published a write-up (Dec 11) showing that he pulled the secret signing key out of a Sony A7 IV. That key is what the camera uses to digitally "sign" photos as real (C2PA / Content Credentials). He used hardware plugged into the memory card slot and the hot-shoe/multi port, and says the key was protected only by "obfuscation", not proper secure hardware. He says an AI model, Claude on a $20/month plan, wrote a big part of his tools. PetaPixel (Dec 16) and Digital Camera World (Dec 17) both picked it up.

### Why It Matters
Camera makers are selling "proof your photo is real" as the answer to AI fakes. Sony expanded Camera Verify to regular photographers only a couple of weeks ago, and it costs a subscription. If the key can be copied, someone could in theory sign a fake image so it looks like it came from a real camera. Important limits: it needs physical access to the camera, nobody has shown a fake passing Sony's Camera Verify yet, and Sony hasn't commented publicly.

### Why It Suits Me
I'm a working photographer, and the "is this photo real or AI?" question affects my clients and my portfolio directly. I'm also learning AI tools myself, and this story shows AI being used to break the very system meant to fight AI fakes. That's a perfect crossover of my two worlds.

### Hook
"The feature that's supposed to prove your photo isn't AI just got cracked, and AI helped crack it."

### Talking Points
- A researcher pulled the "authenticity" signing key out of a Sony A7 IV. He needed the camera in his hands, but he didn't have to open it up.
- He says the key was only hidden, not truly locked away, and that Claude wrote a lot of the hacking tools.
- Nobody has shown a fake passing Sony's Camera Verify yet. But it proves "verified" is only as strong as how well the company protects its keys.

### My Angle
Content Credentials are a good idea, but don't treat a badge as gospel. As a photographer, your real proof is still your RAW files, your full shoot sequence, your behind-the-scenes and your reputation. Also: AI is now speeding up hackers and researchers alike, so camera companies need real secure hardware, not just hiding things.

### 30–60 Second Script
The feature that's supposed to prove your photo isn't AI just got cracked, and AI helped crack it.

So here's what happened. Sony cameras can digitally "sign" your photos. It's basically a stamp that says "this came from a real camera, not an AI generator." Sony just started offering this verification to regular photographers too.

Last week a security researcher showed he could pull that secret signing key straight out of a Sony A7 IV. He needed the camera physically in his hands, and he says an AI model, Claude, wrote a lot of the tools he used.

Now, to be fair, nobody has shown a fake photo actually passing Sony's verification yet, and Sony hasn't said anything publicly. So no panic.

But here's my take as a photographer: a badge is not proof on its own. Keep your RAW files. Keep your full sequence from the shoot. That's your real receipt.

Would you trust a "verified real" label on a photo? Tell me below.

### Sources
- David Buchanan, "Sony's Camera BootROM Backdoor" (original research, Dec 11, 2026): https://www.da.vidbuchanan.co.uk/blog/sony-backdoor.html
- PetaPixel (Dec 16, 2026): https://petapixel.com/2026/12/16/sony-a7-iv-has-a-security-flaw-that-could-allow-camera-authentication-keys-to-be-stolen/
- Digital Camera World (Dec 17, 2026): https://www.digitalcameraworld.com/tech/artificial-intelligence/a-hacker-used-ai-to-reveal-sonys-anti-ai-authenticity-certificate-could-the-entire-camera-industry-face-this-issue
- Sony Camera Authenticity Solution (official background): https://authenticity.sony.net/camera/en-us/

### Status
NOT RECORDED

---

## TOPIC 2 — Adobe adds an off switch for generative AI in Photoshop and Lightroom

### What Happened
On Dec 16, Adobe added a new setting in Photoshop 28.1, Lightroom Classic 16.1 and Lightroom 10.1 called "Enable generative AI features." It's on by default. If you uncheck it in Preferences, tools like Generative Fill, Generative Expand and Generative Remove are switched off. Non-generative AI tools like Select Subject and Masking keep working. Illustrator and InDesign get the switch in January, and Premiere and After Effects in spring.

### Why It Matters
Lots of photographers, and some clients and contests, want to be able to say "no generative AI was used." Now you can lock that in on your own machine, without losing the time-saving masking tools. Two limits: the switch doesn't remove AI metadata that's already in files, and it doesn't turn off AI in third-party plugins. Adobe itself says this only covers part of what users asked for.

### Why It Suits Me
I edit photos for clients, and "did you use AI on this?" is a real question I get. It's practical, quick to explain, and it touches the bigger AI-in-photography debate my audience cares about.

### Hook
"Photoshop and Lightroom just got an AI off switch, and most people won't know it exists."

### Talking Points
- Where it is: Preferences → uncheck "Enable generative AI features." You need Photoshop 28.1, Lightroom Classic 16.1 or Lightroom 10.1.
- What turns off: Generative Fill, Generative Expand, Generative Remove. What stays: Select Subject and Masking.
- What it doesn't do: it won't clean old AI metadata or block AI inside plugins.

### My Angle
There's a difference between AI that helps you (masking, selecting) and AI that invents pixels. This switch finally separates the two. For event and portrait work, being able to tell a client "nothing in this photo was generated" is a selling point. Turn it on (or off) to match the job.

### 30–60 Second Script
Photoshop and Lightroom just got an AI off switch, and most people won't know it exists.

Adobe added a setting called "Enable generative AI features." Go into Preferences and uncheck it, and things like Generative Fill, Generative Expand and Generative Remove get switched off.

The good part: the helpful AI stays. Select Subject and masking still work. So you keep the speed, but nothing in your photo gets invented.

You'll need the latest versions: Photoshop 28.1, Lightroom Classic 16.1 or Lightroom 10.1.

Two things it doesn't do. It won't remove AI info that's already in old files, and it doesn't touch third-party plugins.

For me, this is huge for client work. If someone asks "was AI used on my photos?", I can give a clear answer.

Would you turn it off, or keep it on? Comment below.

### Sources
- Adobe Blog (official, Dec 16, 2026): https://blog.adobe.com/en/publish/2026/12/16/expanding-choice-control-transparency-over-generative-ai-across-creative-cloud
- MacRumors (Dec 16, 2026): https://www.macrumors.com/2026/12/16/adobe-disable-generative-ai/
- Digital Camera World (Dec 16, 2026): https://www.digitalcameraworld.com/tech/software/creators-pushed-back-and-adobe-listened-photoshop-and-lightroom-now-have-an-off-button-for-genai-heres-how-to-use-it

### Status
NOT RECORDED

---

## TOPIC 3 — Meta's Muse Video 2 makes 30-second AI videos with sound, and it's coming into Instagram and Edits

### What Happened
On Dec 16, Meta launched two new AI models: Muse Video 2 and Muse Image 2. Muse Video 2 can make clips up to 30 seconds with matching audio, extend clips, chain scenes into longer stories and keep characters consistent from a reference image. Meta is putting them into Instagram (turning a photo into a styled video for Stories), the Edits app (new effects), Meta AI chats, and its ad tools. Meta says everything made with them carries an invisible "Content Seal" watermark that labels it as AI.

### Why It Matters
Thirty-second AI clips with sound, built into the apps creators already post from, means even more AI-made video in everyone's feed. That makes real, human, on-location content stand out more, and it gives small businesses a cheap way to make "good enough" promo clips. Photographers and videographers will be competing with that.

### Why It Suits Me
I shoot real events and real people, and I sell that to small businesses. They're exactly who Meta is pitching these tools to. I can speak honestly about where AI video helps and where hiring a real shooter still wins.

### Hook
"Meta just put 30-second AI videos with sound right inside Instagram, so what happens to people like me who film the real thing?"

### Talking Points
- Muse Video 2: up to 30-second clips with synced audio, plus extend and keep-the-character-consistent features.
- It's going into Instagram Stories, the Edits app, Meta AI chats and Meta's ad tools.
- Meta says AI outputs carry an invisible "Content Seal" watermark so they can be labelled.

### My Angle
I'm not anti-AI. Use it for ideas, B-roll fillers or concept tests. But when a feed is full of AI clips, real moments from your event, your restaurant or your wedding are what people trust. Real becomes the premium. And since Instagram already limits reach for unlabelled realistic AI, label honestly.

### 30–60 Second Script
Meta just put 30-second AI videos with sound right inside Instagram, so what happens to people like me who film the real thing?

This week Meta launched Muse Video 2. You type a prompt, or give it a photo, and it makes a clip up to 30 seconds long, with audio that matches. It can extend clips and keep the same character across scenes.

And it's not just a lab demo. Meta is putting it into Instagram Stories, the Edits app, Meta AI chats and its ad tools.

Meta says everything it makes has an invisible watermark so it can be labelled as AI.

Here's my honest take. Use it for ideas, for testing concepts, for fun. But when everyone's feed fills up with AI clips, the real stuff — your actual event, your actual customers — is what people trust. Real becomes the premium.

Would you post an AI video for your business? Let me know.

### Sources
- Meta Newsroom (official, Dec 16, 2026): https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/
- Meta research blog (official, Dec 16, 2026): https://research.meta.ai/blog/muse-video2-and-image2
- Tom's Guide: https://www.tomsguide.com/ai/metas-muse-ai-can-do-tiktok-dances-now-and-its-coming-to-your-instagram-stories-heres-how-to-use-it

### Status
NOT RECORDED

---
