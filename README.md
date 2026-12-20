# 🤖 AI Content Generator Automation using n8n

An AI-powered content generation workflow built using **n8n, google gemini API, HTTP Request, and Google Sheets**.

This workflow automatically generates content based on a user-provided topic, content type, tone, and length. It uses an AI API to generate the content and can store the generated output in Google Sheets for future reference.

## 📌 Project Overview

Creating quality content regularly can be time-consuming.

This project automates the content creation process using n8n and AI integration.

Users provide a topic and select a content type, such as a blog post, social media caption, or email draft. The workflow sends the input to an AI API, generates relevant content, and optionally stores the result in Google Sheets.

The goal is to reduce manual content creation effort and demonstrate how AI and workflow automation can work together.

## ✨ Features

- 🤖 **AI-Powered Content Generation** – Generates content using an AI model.
- 📝 **Multiple Content Types** – Supports blog posts, social media captions, and email drafts.
- 🎯 **Topic-Based Generation** – Creates content based on user-provided topics.
- 🎨 **Customizable Tone** – Supports professional, friendly, creative, and informative tones.
- 📏 **Content Length Control** – Generates short, medium, or long content.
- 📊 **Google Sheets Integration** – Stores generated content automatically.
- ⚡ **Workflow Automation** – Reduces repetitive content creation tasks.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| OpenAI API | AI content generation |
| HTTP Request | API integration |
| Manual Trigger | Workflow execution |
| JavaScript | Data processing |
| Google Sheets | Content storage |
| JSON | Data exchange format |

## 🔄 Workflow Architecture

The automation follows these steps:

1. **Manual Trigger** – Starts the content generation workflow.
2. **Input Configuration** – Collects topic, content type, tone, and length.
4. **AI Processing** – Generates content based on the provided instructions.
5. **Response Processing** – Extracts the generated content from the API response.
6. **Google Sheets** – Optionally stores the generated content with its topic and timestamp.
7. **Output** – Makes the generated content available for review and use.

## 📥 Example Input Data

The workflow accepts input parameters such as:

```json
{
  "topic": "Benefits of AI Automation",
  "contentType": "Blog Post",
  "tone": "Professional",
  "length": "Medium"
}
```

## 🤖 Example Generated Content

**Topic:** Benefits of AI Automation

**Content Type:** Blog Post

**Tone:** Professional

**Generated Content:**

AI automation is transforming the way businesses operate by reducing repetitive tasks, improving efficiency, and enabling smarter decision-making.

By combining artificial intelligence with workflow automation tools, businesses can streamline their processes, save valuable time, and focus more on strategic activities.

From customer support to data processing, AI automation creates opportunities for businesses to improve productivity and deliver better customer experiences.

## 📊 Google Sheets Structure

| Column | Description |
|---|---|
| Topic | User-provided topic |
| Content Type | Blog, caption, or email |
| Tone | Selected writing tone |
| Generated Content | AI-generated output |
| Timestamp | Content generation date |

## 📂 Project Structure

```text
AI-Content-Generator/
│
├── README.md
├── ai-content-generator-workflow.json
│
└── screenshots/
    ├── workflow.png
    ├── input-configuration.png
    ├── ai-generated-content.png
    └── google-sheets-output.png
```

## 🎯 Use Cases

- Social media content creation.
- Blog post generation.
- Marketing email drafting.
- Business content creation.
- Product descriptions.
- Real estate marketing content.
- Digital marketing automation.

## 📈 Future Improvements

- Add AI-powered content summarization.
- Integrate LinkedIn and Instagram publishing.
- Generate SEO-friendly blog posts.
- Add multiple AI model options.
- Create automated content calendars.
- Send generated content through email.
- Add human approval before publishing.
- Generate content in multiple languages.

## 🔐 Security & Best Practices

- Store API keys using n8n credentials.
- Avoid exposing API keys in workflow exports.
- Validate user inputs before sending API requests.
- Review AI-generated content before publishing.
- Monitor API usage and costs.

## 👨‍💻 Author

Created as a hands-on **AI & n8n Workflow Automation Project**.

## ⭐ Support

If you find this project useful, consider giving this repository a ⭐ on GitHub!

---

**Built with ❤️ using n8n and AI Automation.**
