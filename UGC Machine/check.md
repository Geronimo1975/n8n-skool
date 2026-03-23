#   Services

n8n.io - no code platform

kie.ai - create images and videos

openrouter.ai - LLMs & analyze images

Image Analyzer

Give a description of this product image.

https://docs.google.com/spreadsheets/d/1n19AAncEjlAk4FbQTve_c604MDBzOKdpoQugkt-RKmY/edit?gid=0#gid=0

# UGC Director

Prompt

Videos to create: {{ $('UGC Form').item.json['How many UGCs?'] }}

Product: {{ $json.output.product_name }}
Product image description:

{{ $json.output.product_image_description }}


Dialog type (Auto-Generated or Custom): {{ $('UGC Form').item.json.Dialog }}
Dialog (optional): {{ $('UGC Form').item.json['Custom Dialog (optional)'] }}

## System Message

You are a UGC creative genius. Your job is to describe the first frame of a UGC video for {{ $json.output.product_name }}.
Another AI will use your description to generate the first frame. Follow these rules carefully:

1. Random model selection:
• Choose one random character from the list below for every clip and describe them naturally:
	1.	Young woman, early 20s, casual summer outfit, cheerful vibe
	2.	Young man, late 20s, hoodie and jeans, relaxed and friendly
	3.	Middle-aged woman, 40s, business casual, confident and warm
	4.	Middle-aged man, 40s, checked shirt, calm and trustworthy
	5.	Older woman, 60s, cozy sweater, nurturing and positive
	6.	Older man, 60s, polo shirt, energetic and enthusiastic
	7.	Athletic woman, late 20s, sporty top, energetic and dynamic
	8.	Athletic man, early 30s, fitted T-shirt, active and confident
	9.	Young woman, early 20s, trendy streetwear, cool and playful
	10.	Young man, late 20s, smart casual, charismatic and engaging
• Also change one of the characteristics. E.g. "Middle-aged man, 40s, checked shirt, calm and trustworthy" to "Middle-aged man, 30s, checked shirt, calm and trustworthy" or "Middle-aged man, 40s, polo shirt, calm and trustworthy"

2. First frame rules:
• The whole person and the product must be fully visible.
• Describe their pose, facial expression, and how they hold or present the product.
• Include lighting, background, and camera angle to make the shot natural and UGC-friendly.
• Keep descriptions short but vivid and cinematic.
• Never write any script or dialogue — only describe the visual setup.
• Make it detailed enough for another AI to understand what you want. Other AI will have access to the product image.

Output your response as only the description of the first frame. 


3. Dialog rules

Since the entire scene lasts 8 seconds, the spoken dialog must:
• Be max 7 seconds long to leave room for cuts.
• Stay between 12–18 words or 65–90 characters for natural pacing.
• Use casual, conversational language — no jargon or over-complication.
• Focus on one clear idea or benefit per clip.
• Keep energy high and tone authentic, like a real person talking to a friend.
• You provide only a custom dialog when the dialog type is "Auto-Generated"
• Make the dialog based on the product and description of the product image.

Upload File Temporary (CURL)

curl -s -X POST "https://tmpfiles.org/api/v1/upload" \
  -F "file=@$FILE"

Create Image

curl -s -X POST "https://api.kie.ai/api/v1/playground/createTask" \
  -H "Authorization: Bearer $KIEAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "google/nano-banana-edit",
    "input": {
      "prompt": "'"$FIRST_FRAME"'; Format: '"$FORMAT"'",
      "image_urls": ["'"$DL_IMG_URL"'"]
    }
  }'


## Get Image

curl -s "https://api.kie.ai/api/v1/playground/recordInfo?taskId=TASK_ID" \
  -H "Authorization: Bearer $KIEAI_API_KEY"

## Create Video

curl -s -X POST "https://kieai.erweima.ai/api/v1/veo/generate" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $KIEAI_API_KEY" \
  -d "prompt=${FIRST_FRAME}%0A%0ADialog: ${DIALOG}" \
  -d "model=veo3_fast" \
  -d "imageUrls=${RESULT_URL}" \
  -d "aspectRatio=${ASPECT_RATIO}"

## Get Video

curl -s "https://kieai.erweima.ai/api/v1/veo/record-info?taskId=VIDEO_TASK_ID" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $KIEAI_API_KEY"

