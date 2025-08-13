A n8n workflow that collects top news (NewsAPI + RSS), summarizes the day’s most important stories with OpenAI, builds an HTML newsletter, and sends it via Mailchimp. Run it daily (cron) to deliver a friendly, bite-sized AI-written newsletter to your subscribers.

Features:

1.Fetches top headlines from NewsAPI and reads an RSS feed (defaults included).

2.Merges and standardizes items, then prompts OpenAI to generate a concise, upbeat newsletter introduction and bullet highlights.

3.Renders an HTML email using a template.

4.Creates, sets content, and sends a Mailchimp campaign automatically.

5.Easy to customize: change sources, schedule, content prompt, or switch Mailchimp → SMTP.
