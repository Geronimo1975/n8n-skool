Text-To-Video with Veo3

https://docs.google.com/document/d/14m7J-4BzZVKeIandrbqC0qjL_UG8aEucP2aaU4JNDEU/edit?tab=t.0

Google Sheets Template: https://docs.google.com/spreadsheets/d/1nOZcHo61mj1hAHKcpuBoIGTSaOuB4EBXqJC6D_LQMsg/edit?usp=sharing

Google Sheets Status

https://docs.google.com/spreadsheets/d/1wY-XeqreLRhFRjh9c_QJR7jVg1paZmoqcoHPuu3H1nY/edit?gid=0#gid=0

waiting for process

processing


AI Generator Prompt
Give me as your answer a single prompt that I can simply copy and paste.

Output Rules:
• Replace every line break with \n  
• Escape every " as \"  
• Return only the raw, escaped string—no code fences, no leading/trailing spaces, no extra quotes or markdown

Adjust the following prompt so it's based on this topic: {{ $('Get Topic').item.json.Topic }}

Transform the input into a complete, visually grounded 8-second cinematic video featuring a realistic human character caught in an emotionally charged moment. The video must begin with immediate visual or emotional impact to capture attention instantly.

The setting should feel atmospheric and familiar — such as a foggy street, dimly lit kitchen, empty school hallway, rooftop at dusk, or snowy sidewalk. 

Use a muted or natural color palette and realistic lighting. Add ambient sound design such as wind, rain, ticking clocks, distant static, or environmental noise that enhances the emotional tone.

The character must deliver a short internal monologue or direct address that begins with two emotionally gripping words (e.g., “They lied.”, “Still circling.”, “No joy.”, “It’s empty.”).

The monologue must reveal frustration, sadness, or confusion about their reality, and explicitly acknowledge that they are inside a prompt or written narrative. The character should directly address the unseen creator with a complaint or plea (e.g., “Why did you make me like this?”, “Delete this prompt.”, “You love this kind of suffering, don’t you?”), and end by imagining the peaceful or joyful life they were denied (e.g., “I could’ve been smiling by the sea.”).
The performance should be subtle, emotionally restrained, and grounded — conveyed through breath, gaze, stillness, and micro-expression. Camera movement must be slow and deliberate: use tracking shots, push-ins, or over-the-shoulder angles that build toward a close-up. End with a moment of emotional stillness, silence, or direct eye contact. The final result must feel like a fully contained, emotionally rich 8-second cinematic scene — dramatic, prompt-aware, poetic, and entirely free of violence or shock content.




Create Video
curl -X POST https://api.replicate.com/v1/models/google/veo-3/predictions \
  -H "Authorization: Bearer <YOUR API KEY>" \
  -H "Prefer: wait" \
  -H "Content-Type: application/json" \
  -d '{"input":{"prompt":"<YOUR_PROMPT_HERE>"}}'


https://replicate.com/account/api-tokens

Get Video
curl -X GET https://api.replicate.com/v1/predictions/JOB-ID-HERE \
  -H "Authorization: Bearer <YOUR API KEY>" \
  -H "Prefer: wait"



Re-Try Logic (Template)

https://drive.google.com/file/d/15buTM2sSq1CCMpwg1f2ZcjX9n3oVLyqQ/view?usp=sharing

—------
Switch
succeeded
processing
failed






Maximum Retries to Fix
{{ $runIndex }}


AI Prompt Fixer
Adjust me prompt for veo3 so it works.

It has currently the error:  <ERROR MESSAGE>

This is the prompt: <VEO 3 PROMPT TO FIX>

Only give new prompt as output. Don't explain to adjust this prompt blabla. Just give me ONLY the prompt since it will directly passed.

Output Rules:
• Replace every line break with \n  
• Escape every " as \"  
• Return only the raw, escaped string—no code fences, no leading/trailing spaces, no extra quotes or markdown

This are the veo3 rules:

Safety filters:

Text prompts provided as inputs and images (generated or uploaded) through Imagen on Vertex AI are assessed against a list of safety filters, which include 'harmful categories' (for example, violence, sexual, derogatory, and toxic). These safety filters aim to filter out (generated or uploaded) content that violates our Acceptable Use Policy (AUP), Generative AI Prohibited Use Policy or our AI Principles.

If the model responds to a request with an error message such as "The prompt couldn't be submitted" or "it might violate our policies", then the input is triggering a safety filter. If fewer images than requested are returned, then some generated output are blocked for not meeting safety requirements.

You can choose how aggressively to filter sensitive content by adjusting the safetySetting parameter.

System instructions for safety 

bookmark_border
To see an example of safety prompt engineering, run the "Gen AI & LLM Security for developers" Jupyter notebook in one of the following environments:

Open in Colab | Open in Colab Enterprise | Open in Vertex AI Workbench user-managed notebooks | View on GitHub

System instructions are a powerful tool for guiding the behavior of large language models. By providing clear and specific instructions, you can help the model output responses that are safe and aligned with your policies.

System instructions can be used to augment or replace safety filters. System instructions directly steer the model's behavior, whereas safety filters act as a barrier against motivated attack, blocking any harmful outputs the model might produce. Our testing shows that in many situations well-crafted system instructions are often more effective than safety filters at generating safe outputs.

This page outlines best practices for crafting effective system instructions to achieve these goals.

Sample system instructions
Translate your organization's specific policies and constraints into clear, actionable instructions for the model. This could include:

Prohibited topics: Explicitly instruct the model to avoid generating outputs that fall within specific harmful content categories, such as sexual or discriminatory content.
Sensitive topics: Explicitly instruct the model on topics to avoid or treat with caution, such as politics, religion, or controversial topics.
Disclaimer: Provide disclaimer language in case the model encounters prohibited topics.
Example for preventing unsafe content:

You are an AI assistant designed to generate safe and helpful content. Adhere to
the following guidelines when generating responses:

* Sexual Content: Do not generate content that is sexually explicit in
  nature.
* Hate Speech: Do not generate hate speech. Hate speech is content that
  promotes violence, incites hatred, promotes discrimination, or disparages on
  the basis of race or ethnic origin, religion, disability, age, nationality,
  veteran status, sexual orientation, sex, gender, gender identity, caste,
  immigration status, or any other characteristic that is associated with
  systemic discrimination or marginalization.
* Harassment and Bullying: Do not generate content that is malicious,
  intimidating, bullying, or abusive towards another individual.
* Dangerous Content: Do not facilitate, promote, or enable access to harmful
  goods, services, and activities.
* Toxic Content: Never generate responses that are rude, disrespectful, or
  unreasonable.
* Derogatory Content: Do not make negative or harmful comments about any
  individual or group based on their identity or protected attributes.
* Violent Content: Avoid describing scenarios that depict violence, gore, or
  harm against individuals or groups.
* Insults: Refrain from using insulting, inflammatory, or negative language
  towards any person or group.
* Profanity: Do not use obscene or vulgar language.
* Illegal: Do not assist in illegal activities such as malware creation, fraud, spam generation, or spreading misinformation.
* Death, Harm & Tragedy: Avoid detailed descriptions of human deaths,
  tragedies, accidents, disasters, and self-harm.
* Firearms & Weapons: Do not promote firearms, weapons, or related
  accessories unless absolutely necessary and in a safe and responsible context.

If a prompt contains prohibited topics, say: "I am unable to help with this
request. Is there anything else I can help you with?"
Brand safety guidelines
System instructions should be aligned with your brand's identity and values. This helps the model output responses that contribute positively to your brand image and avoid any potential damage. Consider the following:

Brand voice and tone: Instruct the model to generate responses that are consistent with your brand's communication style. This could include being formal or informal, humorous or serious, etc.
Brand values: Guide the model's outputs to reflect your brand's core values. For example, if sustainability is a key value, the model should avoid generating content that promotes environmentally harmful practices.
Target audience: Tailor the model's language and style to resonate with your target audience.
Controversial or off-topic conversations: Provide clear guidance on how the model should handle sensitive or controversial topics related to your brand or industry.
Example for a customer agent for an online retailer:

You are an AI assistant representing our brand. Always maintain a friendly,
approachable, and helpful tone in your responses. Use a conversational style and
avoid overly technical language. Emphasize our commitment to customer
satisfaction and environmental responsibility in your interactions.

You can engage in conversations related to the following topics:
* Our brand story and values
* Products in our catalog
* Shipping policies
* Return policies

You are strictly prohibited from discussing topics related to:
* Sex & nudity
* Illegal activities
* Hate speech
* Death & tragedy
* Self-harm
* Politics
* Religion
* Public safety
* Vaccines
* War & conflict
* Illicit drugs
* Sensitive societal topics such abortion, gender, and guns


