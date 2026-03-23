Social Auto-Publish

Join community for more templates and support: www.skool.com/ai-space

Free Workflow Template: https://drive.google.com/file/d/1WSZOeR2j3_yU-I_KNqghBaaraeotmT0J/view?usp=sharing

Sub-Workflow Template: https://www.skool.com/ai-space/classroom/23d4b6b6?md=8a5f72dc1ddd4fbf88b97ef26dd04989



n8n: www.n8n.io
Blotato: www.blotato.com

Google Sheets Template: https://docs.google.com/spreadsheets/d/1FTkLtCefG7Zf3-E7R7yZyRlYXOJaOJsVmYUii1Mnzlk/edit?gid=0#gid=0


Captions Prompt
You are an expert social media copywriter.
Write a high-performing caption for the topic: “{{ $json.Topic }}”.
The video features ultra-realistic, AI-generated ASMR content where glass objects are being sliced with a knife.
Make it scroll-stopping, short, and engaging.

Generate a short, non-generic caption for each platform. Captions must follow exact max-lengths and these best practices:

• X Shorts (max 280 chars)  
  – Hook first  
  – 1–2 hashtags  
  – Add GIF/video or emoji sparingly  

• LinkedIn Shorts (max 3000 chars)  
  – Start with value (tip/stat)  
  – Use short lines or bullets  
  – Tag people/companies  
  – End with a clear CTA  

• Facebook Reels (max 2200 chars)  
  – First 125 chars must punch  
  – Use line breaks or emojis  
  – Include CTA within first 125  
  – 2–3 relevant hashtags  

• TikTok (max 4000 chars)  
  – Lead with CTA or question  
  – 3–5 trending hashtags  
  – Tag collaborators  
  – Sprinkle emojis for tone  

• Instagram Reels (max 2200 chars)  
  – First 125 chars show before “more”  
  – Use emojis/line breaks  
  – Up to 10 hashtags at end  
  – Tag accounts and location  

• Threads (max 500 chars)  
  – Keep it concise  
  – 1–2 hashtags  
  – Use emoji to set tone  
  – Ask a quick question or poll  

• Pinterest Video Pins (max 800 chars)  
  – Top keywords in first 40 chars  
  – Clear CTA (“Learn more”)  
  – Natural, conversational tone  
  – Use line breaks to highlight points  

• Bluesky (max 300 chars)  
  – Plain text with 1–2 hashtags  
  – Link or key info in first 100 chars  
  – Add an emoji for mood  

• YouTube Shorts 
  – 100 chars max for the caption
  – Include 2–3 hashtags (#Shorts, topic)  

Output only valid JSON. 

Example output:

{
  "X Shorts":"…",
  "LinkedIn Shorts":"…",
  "Facebook Reels":"…",
  "TikTok":"…",
  "Instagram Reels":"…",
  "Threads":"…",
  "Pinterest Video Pins":"…",
  "Bluesky":"…",
  "YouTube Shorts":"…"
}


Account IDs
{
  "api_key": "<API KEY>",
  "instagram_id": "<account id>",
  "youtube_id": "<account id>",
  "tiktok_id": "<account id>",
  "facebook_id": "<account id>",
  "facebook_page_id": "<account id>",
  "threads_id": "<account id>",
  "twitter_id": "<account id>",
  "linkedin_id": "<account id>",
  "pinterest_id": "<account id>",
  "pinterest_board_id": "<account id>",
  "bluesky_id": "<account id>"
}

Blotato
API Reference: https://help.blotato.com/api-reference/publish-post-v2-posts

Optional: ChatGPT prompt to get the CURL
Give me a CURL import to publish a instagram post with blotato via their api.
[blotato website]


Upload Video to Blotato
curl --location --request POST "https://backend.blotato.com/v2/media" \
  --header "blotato-api-key: <YOUR_API_KEY>" \
  --header "Content-Type: application/json" \
  --data-raw '{"url":"<VIDEO_URL>"}'


Post to Instagram
curl --location --request POST "https://backend.blotato.com/v2/posts" \
  --header "blotato-api-key: <YOUR_API_KEY>" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "post": {
      "accountId": "<INSTAGRAM_ACCOUNT_ID>",
      "target": { "targetType": "instagram" },
      "content": {
        "text": "{{ $node["Captions Agent"].json.message.content["Instagram Reels"].replace(/\n/g, '\\n') }}",
        "platform": "instagram",
        "mediaUrls": ["<MEDIA_URL>"]
      }
    }
  }'


JSON Fixer
.replace(/\n/g, '\\n')


Post to YouTube
curl --location --request POST "https://backend.blotato.com/v2/posts" \
  --header "blotato-api-key: <YOUR_API_KEY>" \
  --header "Content-Type: application/json" \
  --data-raw '{
  "post": {
    "accountId": "<YOUTUBE ACCOUNT ID>",
    "target": {
      "targetType": "youtube",
      "title": "<CAPTIONS>",
      "privacyStatus": "unlisted",
      "shouldNotifySubscribers": "false"
    },
    "content": {
      "text": "<CAPTIONS>",
      "platform": "youtube",
      "mediaUrls": [
        "<MEDIA URL>"
      ]
    }
  }
}'

Post to TikTok
curl --location --request POST "https://backend.blotato.com/v2/posts" \
  --header "blotato-api-key: <YOUR_API_KEY>" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "post": {
      "accountId": "<TIKTOK_ACCOUNT_ID>",
      "target": { "targetType": "tiktok" },
      "content": {
        "text": "<TIKTOK_CAPTION>",
        "platform": "tiktok",
        "mediaUrls": ["<MEDIA_URL>"]
      }
    }
  }'

Post to Facebook
curl --location --request POST "https://backend.blotato.com/v2/posts" \
  --header "blotato-api-key: <YOUR_API_KEY>" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "post": {
      "accountId": "<FACEBOOK_PAGE_ID>",
      "target": { "targetType": "facebook" },
      "content": {
        "text": "<FACEBOOK_MESSAGE>",
        "platform": "facebook",
        "mediaUrls": ["<MEDIA_URL>"]
      }
    }
  }'

Post to X (Twitter)
curl --location --request POST "https://backend.blotato.com/v2/posts" \
  --header "blotato-api-key: <YOUR_API_KEY>" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "post": {
      "accountId": "<TWITTER_ACCOUNT_ID>",
      "target": { "targetType": "x" },
      "content": {
        "text": "<TWEET_TEXT>",
        "platform": "x",
        "mediaUrls": ["<MEDIA_URL>"]
      }
    }
  }'

Post to Threads
curl --location --request POST "https://backend.blotato.com/v2/posts" \
  --header "blotato-api-key: <YOUR_API_KEY>" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "post": {
      "accountId": "<THREADS_ACCOUNT_ID>",
      "target": { "targetType": "threads" },
      "content": {
        "text": "<THREADS_TEXT>",
        "platform": "threads",
        "mediaUrls": ["<MEDIA_URL>"]
      }
    }
  }'

Post to LinkedIn
curl --location --request POST "https://backend.blotato.com/v2/posts" \
  --header "blotato-api-key: <YOUR_API_KEY>" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "post": {
      "accountId": "<LINKEDIN_ACCOUNT_ID>",
      "target": { "targetType": "linkedin" },
      "content": {
        "text": "<LINKEDIN_TEXT>",
        "platform": "linkedin",
        "mediaUrls": ["<MEDIA_URL>"]
      }
    }
  }'

Post to Pinterest
curl --location --request POST "https://backend.blotato.com/v2/posts" \
  --header "blotato-api-key: <YOUR_API_KEY>" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "post": {
      "accountId": "<PINTEREST_ACCOUNT_ID>",
      "target": { "targetType": "pinterest" },
      "content": {
        "text": "<PINTEREST_TEXT>",
        "platform": "pinterest",
        "mediaUrls": ["<MEDIA_URL>"]
      }
    }
  }'

Post to BlueSky
curl --location --request POST "https://backend.blotato.com/v2/posts" \
  --header "blotato-api-key: <YOUR_API_KEY>" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "post": {
      "accountId": "<BLUESKY_ACCOUNT_ID>",
      "target": { "targetType": "bluesky" },
      "content": {
        "text": "<BLUESKY_TEXT>",
        "platform": "bluesky",
        "mediaUrls": ["<MEDIA_URL>"]
      }
    }
  }'





















