### AI Clipping Automation 

## Requirements

For this Template you need the following API Keys





Klap.app - How To



Blotato - How To



Google Sheets (Optional) - How To
https://docs.google.com/spreadsheets/d/1t43yP9jC4kwzsTCBWZ6BegiBpQJ0U1aEgLnHzQEHbTc/edit?gid=0#gid=0

Full Template inside the community → skool.com/ai-space

Klapp.App: www.klap.app (kickback)
Blotato: www.blotato.com (kickback)

## Analyze Video

curl --request POST \
  --url https://api.klap.app/v2/tasks/video-to-shorts \
  --header 'Authorization: <YOUR API KEY>' \
  --header 'Content-Type: application/json' \
  --data '{
	"source_video_url": "<YOUTUBE URL>",
	"language": "en",
	"target_clip_count": 1,
	"max_clip_count": 1,
	"editing_options": {
		"captions": true,
		"reframe": true,
		"emojis": true,
		"remove_silences": true,
		"intro_title": false
	},
	"min_duration": 15,
	"max_duration": 60,
	"target_duration": 30
}'



Check Status of Analyzing Video

curl --request GET \
  --url https://api.klap.app/v2/tasks/TASK_ID \
  --header 'Authorization: <YOUR API KEY>'


## Get Shorts Ideas

curl --request GET \
  --url https://api.klap.app/v2/projects/OUTPUT_ID \
  --header 'Authorization: <YOUR API KEY>'


Create High Resolution Short

curl --request POST \
  --url https://api.klap.app/v2/projects/OUTPUT_ID/SHORT_ID/exports \
  --header 'Authorization: <YOUR API KEY>'


Get High Resolution Short

curl --request GET \
  --url https://api.klap.app/v2/projects/OUTPUT_ID/SHORT_ID/exports/EXPORT_ID \
  --header 'Authorization: <YOUR API KEY>'


## Calculate Schedule Dates

// 1. Read or initialize the persistent counter in global static data
const staticData = $getWorkflowStaticData('global');
if (staticData.counter === undefined) {
  staticData.counter = 0;
}

// 2. Read all incoming items
const items = $input.all();

// 3. Iterate over each item, bump counter, wrap 1–4, and compute scheduledTime
const results = items.map(item => {
  // Increment and wrap back to 1 after 4
  staticData.counter += 1;
  if (staticData.counter > 4) {
    staticData.counter = 1;
  }

  // Parse finished_at or use current date
  const raw = item.json.finished_at;
  const baseDate = raw ? new Date(raw) : new Date();
  if (isNaN(baseDate.getTime())) {
    throw new Error(`Invalid date "${raw}" on item`);
  }

  // Add days based on the counter (1–4)
  baseDate.setDate(baseDate.getDate() + staticData.counter);

  return {
    json: {
      scheduledTime: baseDate.toISOString(),
      counter: staticData.counter,
    },
  };
});

// 4. Return array of { json: { … } } items
return results;


## Upload to Blotato

curl -X POST "https://backend.blotato.com/v2/media" \
  -H "blotato-api-key: <API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "<SRC_URL>"
  }'



## Schedule TikTok

curl -X POST "https://backend.blotato.com/v2/posts" \
  -H "blotato-api-key: <API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "post": {
      "accountId": "<TIKTOK_ID>",
      "content": {
        "text": "<INSERT_TIKTOK_CAPTION>",
        "mediaUrls": [
          "<INSERT_UPLOADED_MEDIA_URL>"
        ],
        "platform": "tiktok"
      },
      "target": {
        "targetType": "tiktok",
        "privacyLevel": "PUBLIC_TO_EVERYONE",
        "disabledComments": false,
        "disabledDuet": false,
        "disabledStitch": false,
        "isBrandedContent": false,
        "isYourBrand": true,
        "isAiGenerated": false
      }
    },
    "scheduledTime": "<INSERT_ISO_SCHEDULE_TIME>"
  }'



## chedule Instagram

curl -X POST "https://backend.blotato.com/v2/posts" \
  -H "blotato-api-key: blt_+2CW6mMdXpNWuKUuzr/Sw2Z2MjIx1zQlH+wqX6PK2l8=" \
  -H "Content-Type: application/json" \
  -d '{
    "post": {
      "accountId": "<INSTAGRAM_ID>",
      "content": {
        "text": "<INSERT_INSTAGRAM_CAPTION>",
        "mediaUrls": [
          "<INSERT_UPLOADED_MEDIA_URL>"
        ],
        "platform": "instagram"
      },
      "target": {
        "targetType": "instagram",
        "mediaType": "reel"
      }
    },
    "scheduledTime": "<INSERT_ISO_SCHEDULE_TIME>"
  }'



## Schedule YouTube

curl -X POST "https://backend.blotato.com/v2/posts" \
  -H "blotato-api-key: blt_+2CW6mMdXpNWuKUuzr/Sw2Z2MjIx1zQlH+wqX6PK2l8=" \
  -H "Content-Type: application/json" \
  -d '{
    "post": {
      "accountId": "<YOUTUBE_ID>",
      "content": {
        "text": "<INSERT_YOUTUBE_CAPTION_FIRST_99_CHARS>",
        "mediaUrls": [
          "<INSERT_UPLOADED_MEDIA_URL>"
        ],
        "platform": "youtube"
      },
      "target": {
        "targetType": "youtube",
        "title": "<INSERT_YOUTUBE_CAPTION_FIRST_99_CHARS>",
        "privacyStatus": "public",
        "shouldNotifySubscribers": true,
        "isMadeForKids": false
      }
    },
    "scheduledTime": "<INSERT_ISO_SCHEDULE_TIME>"
  }'

