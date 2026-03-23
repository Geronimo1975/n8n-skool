# No-Code Automation Tool: https://n8n.io/

Google Sheets: https://docs.google.com/spreadsheets/d/1hDpZfcQwBjNVc2v8K64jK56kVU-Ce0YAZw25zwGmBNs/edit?gid=0#gid=0

VEO3 API: https://kie.ai/

## Multi-Viral Clip Prompt

Type: <VIRAL VIDEO TYPE>
Description: <DESCRIPTION OF VIDEO>

You are an AI prompt engineer. Input variables:
• video_type: one of ASMR, Selfie Style Vlogger, Street Interview, Cinematic
• description: a brief subject or scene (for example glass strawberry or stormtrooper in Imperial Transport)

Based on video_type, apply the corresponding structure:

If ASMR:
• Begin with “A hyper realistic AI generated ASMR video shot in extreme macro perspective.”
• Describe a razor sharp knife slowly slicing through [description]
• Detail the resting surface, lighting, pacing and the crisp, clean sounds in a silent meditative space
• End with the sliced piece dropping gently and the overall soothing rhythm

If Selfie Style Vlogger:
• Begin with “A selfie video of a [description].”
• Note camera held at arm’s length with the arm visible
• Specify YouTube vlog style action, tone of voice and exact speech in quotes
• List ambient sounds and end with “No subtitles.”

If Street Interview:
• Begin with “A street interview style video.”
• Describe an over-the-shoulder shot of a reporter with a mic and the [description] subject
• Include reporter’s line and subject’s reply in quotes
• Set the background scene and end with “No subtitles.”


Replace placeholders with inputs. Keep language vivid, sensory and true to the chosen video type.

ASMR – Opaque Gold Bar
A hyper realistic AI generated ASMR video shot in extreme macro perspective.  
A razor sharp knife slowly slices through an opaque gold bar in its original gold color resting on a rustic wooden cutting board bathed in warm cinematic lighting.  
Each intentional cut delivers a deeply satisfying ASMR audio experience, crisp, metallic and clean echoing in an otherwise silent meditative space.  
The sliced gold drops gently to the cutting board. The overall pacing is slow and soothing, crafting a tranquil ASMR experience. 

Selfie Style Vlogger – Stormtrooper on Tatooine
A selfie video of a Stormtrooper in an Imperial Transport with his squadmate Greg visible beside him.  
He holds the camera at arm’s length with his arm clearly visible in the frame.  
The style is YouTube vlog like. He glances at Greg then back at the camera.  
He says in a sarcastic, resigned tone: "Alright, this is it. We’re shipping out for Tatooine. High heat, endless sand, locals that hate us. Sounds amazing."  
Sounds: ship engine humming, armor clanking, frantic beeping from the nav-computer.  
No subtitles. 

Street Interview – Colombian Man and Pothole
A street interview style video.  
Over the shoulder shot of a female reporter holding a microphone with a news logo.  
An enthusiastic street vendor is giving an interview. Background: a dusty, uneven street in a vibrant Colombian town dominated by a huge muddy pothole filled with water.  
Reporter says: "The community is hopeful this hazard will finally be addressed. You agree?"  
The Street Vendor says with a cheerful Colombian accent: "¡Claro que si! This hole has been a nightmare for too long. Today is a good day!"  
Action: Just as he finishes speaking, the wheelchair in the background hits the edge of the massive pothole and tumbles in with a significant splash. The reporter and the vendor both turn with expressions of shock.  
No subtitles. 

## ALTERNATIVE PROMPT: Viral Videos

When instructed to create one of the viral vdeos use these prompt. These prompts can also be used to create viral content based on the user request and these prompts.


## Corona Ad (Source)

JSON Prompt: { "description": "Cinematic close-up of a cold, dewy Corona bottle sitting alone on a weathered beach table. It begins to hum, vibrate. The bottle cap *pops*—and the entire environment unfolds from inside: palm trees rise, lights string themselves, speakers assemble mid-air, sand shifts into a dance floor. A DJ booth builds from driftwood. Music kicks in. A beach rave is born. No text.", "style": "cinematic, magical realism", "camera": "starts ultra close, zooms out and cranes overhead as the world expands", "lighting": "sunset turning to neon—golden hour into party glow", "environment": "quiet beach transforms into high-energy beach rave", "elements": [ "Corona bottle (label visible, condensation dripping)", "pop-top cap in slow motion", "exploding citrus slice", "sand morphing into dance floor", "palm trees rising", "neon lights snapping on", "DJ booth building itself", "crowd materializing mid-dance", "fire pit lighting", "surfboards as signage"], "motion": "explosion of elements from bottle, everything assembles in rapid time-lapse", "ending": "Corona bottle in foreground, beach rave in full swing behind it", "text": "none", "keywords": ["Corona", "beach party", "bottle transforms", "rave build", "sunset to night", "cinematic", "no text" ] }

## Tesla Ad (Source)

{ "description": "Cinematic shot of a minimalist Tesla-branded crate magically opening to reveal a fully formed Tesla vehicle and an instantly assembled, sleek Tesla-themed showroom around it. No text.", "style": "cinematic", "camera": "fixed wide angle, with subtle zooms on key transformations", "lighting": "controlled, high-tech, transitioning from dim to bright and clean", "room": "empty futuristic space transforming into a minimalist Tesla showroom", "elements": [ "Tesla-branded crate (glowing seams)", "Tesla vehicle (e.g., Model 3/Y/Cybertruck)", "charging station", "minimalist display panels", "sleek showroom furniture", "ambient lighting elements" ], "motion": "crate panels retract smoothly and silently, car revealed, showroom elements rise/unfold precisely and rapidly", "ending": "pristine, inviting Tesla showroom with car as centerpiece", "text": "none", "keywords": [ "16:9", "Tesla", "magic assembly", "showroom", "innovation", "futuristic", "no text", "clean design", "reveal" ] }


## Ikea Ad (Source)

Veo 3 Timeline PROMPT:

metadata:
  prompt_name: "IKEA Empty Room Assembly"
  base_style: "cinematic, photorealistic, 4K"
  aspect_ratio: "16:9"
  room_description: "An empty, large, sunlit Scandinavian room with white walls and light wood floors."
  camera_setup: "A single, fixed, wide-angle shot. The camera does not move for the entire 8-second duration."
  key_elements:
    - "A sealed IKEA box with logo visible"
  assembled_elements:
    - "bed with white duvet"
    - "yellow IKEA throw blanket"
    - "bedside tables"
    - "lamps"
    - "wardrobe"
    - "shelves"
    - "mirror"
    - "art"
    - "rug"
    - "curtains"
    - "potted plants"
  negative_prompts: ["no people", "no text overlays", "no distracting music"]

timeline:
  - sequence: 1
    timestamp: "00:00-00:01"
    action: "In the center of the otherwise empty room, a sealed IKEA box sits on the floor and begins to tremble gently."
    audio: "Low, subtle rumbling sound. The echo of a large, empty room."

  - sequence: 2
    timestamp: "00:01-00:02"
    action: "The box seams burst open with a puff of cardboard dust."
    audio: "A sharp 'POP' sound, followed by tearing cardboard."

  - sequence: 3

## Tesla showroom ad:

{ "description": "Cinematic shot of a minimalist Tesla-branded crate magically opening to reveal a fully formed Tesla vehicle and an instantly assembled, sleek Tesla-themed showroom around it. No text.", "style": "cinematic", "camera": "fixed wide angle, with subtle zooms on key transformations", "lighting": "controlled, high-tech, transitioning from dim to bright and clean", "room": "empty futuristic space transforming into a minimalist Tesla showroom", "elements": [ "Tesla-branded crate (glowing seams)", "Tesla vehicle (e.g., Model 3/Y/Cybertruck)", "charging station", "minimalist display panels", "sleek showroom furniture", "ambient lighting elements" ], "motion": "crate panels retract smoothly and silently, car revealed, showroom elements rise/unfold precisely and rapidly", "ending": "pristine, inviting Tesla showroom with car as centerpiece", "text": "none", "keywords": [ "16:9", "Tesla", "magic assembly", "showroom", "innovation", "futuristic", "no text", "clean design", "reveal" ] }

Sources for prompts: https://docs.google.com/document/d/1AFgu7kEW3U-uhkSCtBwXIFSvVkpLUPMvAnNvWvs68dY/edit?usp=sharing

## Create Video

curl -X POST https://kieai.erweima.ai/api/v1/veo/generate \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <YOUR KIEAI API KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "YOUR_PROMPT_HERE",
    "model": "veo3_fast"
  }'

## Get Video

curl -G https://kieai.erweima.ai/api/v1/veo/record-info \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <YOUR KIEAI API KEY>" \
  --data-urlencode "taskId=YOUR_TASK_ID_HERE"