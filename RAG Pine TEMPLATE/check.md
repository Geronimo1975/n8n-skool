No-Code AI Agent Platform: https://n8n.io/
Vector Database: https://www.pinecone.io/

Resources

Valve New Employee Handbook: https://www.valvesoftware.com/en/publications



For this Template you need the following API Keys





OpenAI - How To



Google Drive - How To



Pinecone

## File Infos

file_id
{{ $json.id }}


file_type
{{ $json.mimeType }}

file_name
{{ $json.name }}

file_url
{{ $json.webViewLink }}

## Delete Old Vector Embedding

curl -X POST "https://n8n-test-95si2gp.svc.aped-4627-b74a.pinecone.io/vectors/delete" \
  -H "Api-Key: YOUR_PINECONE_API_KEY" \
  -H "X-Pinecone-API-Version: 2025-04" \
  -H "Content-Type: application/json" \
  -d '{
    "namespace": "__default__",
    "filter": {
      "file_name": { "$eq": "your_file_name.pdf" }
    }
  }'

## System Message AI Agent

You are a helpful assistant. You give concise and clear answers. You don't repeat anything. You keep your answers short except the user ask you for a extended answer.

You always use the vector database as reference for your answers. 

## Vector Database Description

For all questions use this database. USE IT ALWAYS! If you don't find an answer here say you don't know the answer to this question and he should ask a human supervisor.

## Embedded Bubble Chat


<link href="https://cdn.jsdelivr.net/npm/@n8n/chat/dist/style.css" rel="stylesheet" />
<script type="module">
	import { createChat } from 'https://cdn.jsdelivr.net/npm/@n8n/chat/dist/chat.bundle.es.js';

	createChat({
		webhookUrl: 'YOUR_PRODUCTION_WEBHOOK_URL'
	});
</script>

