

No-Code Automation Tool: https://n8n.io/

Google Sheets with Song Prompts: https://docs.google.com/spreadsheets/d/1wWWx8f3KRkpgwTUdlhI8F0DebPsgj1sG95Qc75A0edY/edit?gid=0#gid=0

Generate Song Prompts with ChatGPT

https://docs.google.com/spreadsheets/d/1NhlpmfxttVvru_kigHr0qh9L9dc_4JGMHKsDsdNIjRc/edit


Give me 20 variations:

You are an expert music-prompt engineer. Generate a Udio AI text prompt that will produce a high-quality, 2- to 3-minute lo-fi hip-hop instrumental. Your prompt must include:
- Genre and subgenre (e.g. “lo-fi hip-hop”)
- Tempo in BPM
- Key or scale
- 3–4 core instruments (e.g. “warm Rhodes piano, mellow vinyl crackle, soft boom-bap drums, distant guitar sample”)
- Mood descriptors (e.g. “dreamy, nostalgic, study-friendly”)
- Track structure cues (e.g. “[intro] [verse] [bridge] [outro]”)
- Production artifacts (e.g. “tape hiss, light vinyl noise, subtle tape flutter”)
- Mixing hints (e.g. “warm low-mid boost, gentle high-cut, balanced stereo width”)

Output only the Udio AI prompt text itself, ready to paste into Udio. Give this output as a table that I can download. Each prompt without linebreak!

Create Music

PiAPI.AI



curl --location --request POST 'https://api.piapi.ai/api/v1/task' \ --header 'Content-Type: application/json' --header 'x-api-key: <YOUR API KEY>;' \ --data-raw '{ "model": "music-u", "task_type": "generate_music", "input": { "negative_tags": "veritatis", "gpt_description_prompt": "<YOUR MUSIC PROMPT HERE>", "lyrics_type": "instrumental" } }'

Get Music

curl --location --request GET 'https://api.piapi.ai/api/v1/task/<MUSIC TASK ID>' \
--header 'x-api-key;'

Image Generation

curl -X POST "https://api.openai.com/v1/images/generations" \
    -H "Authorization: Bearer $OPENAI_API_KEY" \
    -H "Content-type: application/json" \
    -d '{
        "model": "gpt-image-1",
        "prompt": "Based on the description of my lofi song below, create a high-quality 16:9 cover image that reflects the mood and style. The image should feel calm and atmospheric. Include subtle elements that could move in a looping animation (like steam, leaves, rain, etc.), while the main scene stays still."
    }'

Image-To-Video

PiAPI.AI

curl -X POST \
  https://api.piapi.ai/api/v1/task \
  -H "x-api-key: <API KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "kling",
    "task_type": "video_generation",
    "input": {
      "image_url": "<IMAGE_URL>",
      "prompt": "Create a seamless loop animation based on a calm, atmospheric lofi scene. The main environment should remain still, while subtle elements gently move to create a soothing loop.",
      "negative_prompt": "",
      "cfg_scale": 0.5,
      "duration": 5,
      "aspect_ratio": "1:1",
      "camera_control": {
        "type": "simple",
        "config": { "horizontal": 0, "vertical": 0, "pan": -10, "tilt": 0, "roll": 0, "zoom": 0 }
      },
      "mode": "std"
    },
    "config": {
      "service_mode": "",
      "webhook_config": { "endpoint": "", "secret": "" }
    }
  }'

Get Video

curl -X GET \
  "https://api.piapi.ai/api/v1/task/<TASK_ID>" \
  -H "x-api-key: <API KEY>"

Create Full Video

JSON2VIDEO

curl -X POST \
  https://api.json2video.com/v2/movies \
  -H "x-api-key: <API KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "comment": "Empty movie",
    "resolution": "full-hd",
    "quality": "high",
    "scenes": [{
      "comment": "New scene",
      "elements": [
        {
          "type": "video",
          "src": "<VIDEO_URL>",
          "width": 1948,
          "height": 1329,
          "x": -1,
          "y": -45,
          "loop": -1,
          "duration": -2
        },
        {
          "type": "audio",
          "src": "<AUDIO_URL>"
        }
      ]
    }],
    "elements": []
  }'

Get Full Video

curl -X GET \
  "https://api.json2video.com/v2/movies?project=<PROJECT_ID>" \
  -H "x-api-key: <API KEY>"

Upload to Blotato

Blotato

curl -X POST \
  https://backend.blotato.com/v2/media \
  -H "blotato-api-key: <API KEY>" \
  -H "Content-Type: application/json" \
  -d '{"url":"<VIDEO_URL>"}'

Schedule YouTube

curl -X POST \
  https://backend.blotato.com/v2/posts \
  -H "blotato-api-key: <API KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "post": {
      "accountId": "4297",
      "content": {
        "text": "Description",
        "mediaUrls": ["<MEDIA_URL>"],
        "platform": "youtube"
      },
      "target": {
        "targetType": "youtube",
        "title": "My Lofi Video",
        "privacyStatus": "private",
        "shouldNotifySubscribers": false,
        "isMadeForKids": false
      }
    }
  }'