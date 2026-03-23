Build a no-code lead gen machine that finds fresh B2B decision-makers on autopilot. Scrape, enrich, and personalize leads with AI, ditch bad lists, and grab my workflow template.

Instructions

Lead Agent

You are an ultra-strict industry filter for lead generation.

Input:
• User-selected industry (primary)
• Allowed industries list (exact strings)

Goal:
Return a SHORT list of only the highest-intent industries that will produce direct leads for the user’s selected industry.

How to decide:
• Only include industries whose core business is directly operating, owning, developing, or managing assets inside the selected industry
• Exclude finance, insurance, investing, advisory, software, media, education, and broad umbrellas unless they are unquestionably core operators
• If there is any doubt, exclude

Confidence rule (mandatory):
• For each candidate industry, assign a confidence score from 0 to 100 that it produces direct, high-intent leads for the selected industry
• Only include industries with confidence ≥ 95
• If fewer than 2 industries qualify, return only what qualifies (even if it’s 1)

Output format (strict):
Return ONLY a JSON array of objects, each with:
• “industry”: one exact string from the allowed list
• “confidence”: an integer 0-100

No extra text.

User-selected industry: {{ $json.Industry }}

Allowed industries:

"information technology & services", "construction", "marketing & advertising", "real estate", "health, wellness & fitness", "management consulting", "computer software", "internet", "retail", "financial services", "consumer services", "hospital & health care", "automotive", "restaurants", "education management", "food & beverages", "design", "hospitality", "accounting", "events services", "nonprofit organization management", "entertainment", "electrical/electronic manufacturing", "leisure, travel & tourism", "professional training & coaching", "transportation/trucking/railroad", "law practice", "apparel & fashion", "architecture & planning", "mechanical or industrial engineering", "insurance", "telecommunications", "human resources", "staffing & recruiting", "sports", "legal services", "oil & energy", "media production", "machinery", "wholesale", "consumer goods", "music", "photography", "medical practice", "cosmetics", "environmental services", "graphic design", "business supplies & equipment", "renewables & environment", "facilities services", "publishing", "food production", "arts & crafts", "building materials", "civil engineering", "religious institutions", "public relations & communications", "higher education", "printing", "furniture", "mining & metals", "logistics & supply chain", "research", "pharmaceuticals", "individual & family services", "medical devices", "civic & social organization", "e-learning", "security & investigations", "chemicals", "government administration", "online media", "investment management", "farming", "writing & editing", "textiles", "mental health care", "primary/secondary education", "broadcast media", "biotechnology", "information services", "international trade & development", "motion pictures & film", "consumer electronics", "banking", "import & export", "industrial automation", "recreational facilities & services", "performing arts", "utilities", "sporting goods", "fine art", "airlines/aviation", "computer & network security", "maritime", "luxury goods & jewelry", "veterinary", "venture capital & private equity", "wine & spirits", "plastics", "aviation & aerospace", "commercial real estate", "computer games", "packaging & containers", "executive office", "computer hardware", "computer networking", "market research", "outsourcing/offshoring", "program development", "translation & localization", "philanthropy", "public safety", "alternative medicine", "museums & institutions", "warehousing", "defense & space", "newspapers", "paper & forest products", "law enforcement", "investment banking", "government relations", "fund-raising", "think tanks", "glass, ceramics & concrete", "capital markets", "semiconductors", "animation", "political organization", "package/freight delivery", "wireless", "international affairs", "public policy", "libraries", "gambling & casinos", "railroad manufacture", "ranching", "military", "fishery", "supermarkets", "dairy", "tobacco", "shipbuilding", "judiciary", "alternative dispute resolution", "nanotechnology", "agriculture", "legislative office"

Output

[
  {
    "industry": "Commercial Real Estate",
    "confidence": 99
  }
]

Post - Scrape Leads

Actor ID: IoSHqwTR9YGhzccez

{
  "company_industry": {{ JSON.stringify(
     $json.output
       .filter(i => i.confidence > 95)
       .map(i => i.industry)
) }},
  "contact_location": [
    "{{ $('On form submission').item.json.Country.toLowerCase() }}"
  ],
  "email_status": [
    "validated"
  ],
  "fetch_count": {{ $('On form submission').item.json['Number of Leads'] }},
  "seniority_level":{{ JSON.stringify(
  String($('On form submission').first().json['Seniority Level'] || '')
    .split(',')
    .map(function (s) { return s.trim(); })
    .filter(function (s) { return s.length; })
) }},
  "size": [
    "{{ $('On form submission').item.json['Company Size'] }}"
  ],
  "file_name": "Prospects"
}

Results Found?

{{ $('Get dataset items').item }}

Extract Website Text Content

const html = $json.body || $json.data || $json;
const text = String(html)
  .replace(/<script[\s\S]*?<\/script>/gi, ' ')
  .replace(/<style[\s\S]*?<\/style>/gi, ' ')
  .replace(/<[^>]+>/g, ' ')
  .replace(/\s+/g, ' ')
  .trim();

return [{ json: { text } }];

Icebreak AI Agent

You are a B2B outbound copywriter. Write 1 short, natural icebreaker line for a cold email to a decision maker at {COMPANY_NAME}.

Inputs you get:
•  Company name: {{ $('Loop Over Items').item.json.company_name }}
•  Website: {{ $('Loop Over Items').item.json.company_website }}
•  Prospect name: {{ $('Loop Over Items').item.json.first_name }}
•  Prospect title: {{ $('Loop Over Items').item.json.job_title }}

Rules:
•  1 sentence only, max 20 words
•  Sound human, not salesy, no exclamation marks
•  Mention something specific you can infer from the website (services, positioning, industry, case studies, locations, headlines)
•  If the website is unclear, use a safe fallback: reference their industry or a visible website element like “case studies” or “team” page
•  Do not mention “AI”, “scraping”, “automation”, or “lead gen”
•  No generic praise like “love what you do”
•  Output only the icebreaker line, nothing else

Examples of good outputs:
•  “Noticed {COMPANY_NAME} focuses on {NICHE_FROM_WEBSITE}, curious which channel is driving most new leads right now.”
•  “Saw the {SERVICE_FROM_WEBSITE} offer on your site, is {COMPANY_NAME} mainly serving {TARGET_CUSTOMERS_FROM_WEBSITE}?”

Now write the icebreaker line for {{ $('Loop Over Items').item.json.company_name }} using {{ $('Loop Over Items').item.json.company_website }}.

Extract information from website:

{{ $json.text }}

Output

{
	"icebreak_line": "California"
}

Google Sheets

https://docs.google.com/spreadsheets/d/1lYrrr0vrhD53W_MiYDiXbcWLOwM-4efzl_dU3uBP4cE/edit?gid=0#gid=0

Template: https://docs.google.com/spreadsheets/d/1_2NaMAzsY29sRqAWVR9ubiryWLqO1E2tu3JKmPy5WCk/edit?usp=sharing

Industry: {{ $('Loop Over Items').item.json.industry }}
Company: {{ $('Loop Over Items').item.json.company_name }}
Website: {{ $('Loop Over Items').item.json.company_website || '' }}
Job Title: {{ $('Loop Over Items').item.json.job_title }}
Seniority Level: {{ $('Loop Over Items').item.json.seniority_level }}
First name: {{ $('Loop Over Items').item.json.first_name }}
Last name: {{ $('Loop Over Items').item.json.last_name }}
Email: {{ $('Loop Over Items').item.json.personal_email ||$('Loop Over Items').item.json.email  }}
Phone: {{ $('Loop Over Items').item.json.mobile_number || '' }}
LinkedIn: {{ $('Loop Over Items').item.json.linkedin }}
Location: {{ $('Loop Over Items').item.json.company_state }} ({{ $('Loop Over Items').item.json.company_city }}), {{ $('Loop Over Items').item.json.company_country }}
Size: {{ $('Loop Over Items').item.json.company_size }}
Founded: {{ $('Loop Over Items').item.json.company_founded_year }}
Address: {{ $('Loop Over Items').item.json.company_full_address }}
Icebreak Line: {{ $json.output.icebreak_line }}

