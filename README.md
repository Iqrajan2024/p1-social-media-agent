# AI Social Media Agent For CSS UOP 

An AI-powered social media content creation workflow built using n8n for the Computing Students Society (CSS), University of Peshawar.The workflow helps to create social media content for LinkedIn, X (Twitter), and Instagram. It generates platform-specific posts, creates a matching image, and asks a human to approve the content before adding it to the content calendar.

DEMO VIDEO LINK: https://www.loom.com/share/8d38f277ee33467a9e2ea05db7c4dcc4

---

## 1. Project Overview

The user provides a topic or idea, and the workflow:

1. Generates a LinkedIn post.
2. Generates an X post.
3. Generates an Instagram caption.
4. Checks the posts against predefined rules.
5. Regenerates posts if they fail validation.
6. Creates an image related to the topic.
7. Sends the content to a human for approval.
8. Collects feedback if the content is rejected.
9. Regenerates the requested content based on feedback.
10. Adds approved content to a Google Sheets content calendar.

## 2. Brand Information

The workflow is designed for the **Computing Students Society (CSS), University of Peshawar**.

Website: https://cssuop.org/

LinkedIn: https://pk.linkedin.com/company/computing-students-society

CSS is a student-focused society that promotes computing, technology, collaboration, and learning opportunities.

### Brand Voice

For this project, a `voice.md` file was created to describe how CSS should communicate.The brand voice card contains the tone of the brand, what to include and what not to include in the posts, along with some reference posts.

The workflow uses the instructions in `voice.md`, which are manually included in the AI system prompt.

The voice file is not dynamically loaded by the workflow.

## 3. How the Workflow Works

The project uses n8n to connect AI models, forms, validation steps, image generation, email, and Google Sheets.

### Main Workflow

The content creation process follows these steps:

**Step 1: Submit an Idea**

The user opens the n8n form and enters a topic or idea for a social media post.

**Step 2: Generate Social Media Posts**

The AI generates three different versions of the submitted idea:

- LinkedIn post
- X post
- Instagram caption

The system prompt provides the brand voice and platform-specific instructions.

**Step 3: Validate the Posts**

A Python validation node checks whether the generated content follows the required rules.

**Step 4: Regenerate Invalid Posts**

If the posts fail validation, the workflow sends them back to the AI for improvement.

The regenerated posts are checked again.

**Step 5: Generate an Image**

The AI creates an image prompt based on the topic and generated posts.

Cloudflare Workers AI is used to generate the promotional image with FLUX.1 Schnell.

The generated image is then uploaded to Google Drive.

**Step 6: Send Content for Human Approval**

The workflow sends an approval email containing:

- LinkedIn post
- X post
- Instagram caption
- Image
- Approval and rejection options

**Step 7: Handle the Approval Decision**

If the content is approved, the workflow proceeds to the content calendar.

If the content is rejected, the workflow collects feedback through a form.

The user can provide instructions for improving the posts and decide whether the image should also be regenerated.

**Step 8: Regenerate Content Using Feedback**

The AI uses the human feedback to improve the posts.

If image regeneration is requested, a new image is generated and uploaded.

If image regeneration is not requested, the existing image is reused.

The revised content is then sent for approval again.

**Step 9: Store Approved Content**

Once approved, the final posts and image information are added to the Google Sheets content calendar.

The workflow does not directly publish posts to LinkedIn, X, or Instagram.

---

## 4. Evaluation and Results

The workflow was evaluated using 10 different topics.

Each topic generated three posts:

- One LinkedIn post.
- One X post.
- One Instagram post.

This resulted in **30 generated posts across 10 test cases**.



### Automated Evaluation

The workflow uses eight automated validation checks.

| Metric | Result |
|---|---:|
| Total test cases | 10 |
| Total generated posts | 30 |
| Passed automated validation | 9 |
| Failed automated validation | 1 |
| Automated validation pass rate | 90% |

The automated checks verify the output structure, platform limits, hashtag counts, banned words, empty posts, and call-to-action presence.

### Manual Evaluation

Manual evaluation was used to check the quality of the generated content.

The following criteria were considered:

- Brand voice.
- Topic relevance.
- Factual grounding.
- Overall content quality.

Results:

| Check | How | Passed |
|---|---|---:|
| Automated validation (platform length rules, hashtags, banned words, empty posts, and CTA) | Python code | 9/10 |
| Brand voice (CSS tone, personality, and communication style) | Manual review | 10/10 |
| Topic relevance (content addresses the submitted topic) | Manual review | 10/10 |
| Factual grounding (no unsupported claims or misleading statements) | Manual review | 7/10 |
| Overall content quality (relevance, clarity, usefulness, and platform suitability) | Manual review | 6/10 |
| **Overall quality pass rate** | **Manual evaluation** | **6/10 (60%)** |


## 5. Project Files

```text
AI-Social-Media-Agent/
│
├── workflows/
│   ├── social-media-agent.json
│   └── evaluation-workflow.json
│
├── prompts/
│   └── voice.md
│
├── .env.example
├── .gitignore
└── README.md
```

The workflow JSON files contain the exported n8n workflows.

The voice.md file contains the CSS brand voice instructions used in the AI system prompt.

The screenshots folder contains visual evidence of the workflow and its results.

## 6. Technology Choices

The following tools were selected to build the workflow:

| Technology | Purpose |
|---|---|
| n8n | Connects the different services and manages the complete automation workflow. |
| Google Gemini | Generates platform-specific social media posts and image prompts. |
| Python | Validates generated posts against predefined content rules. |
| Cloudflare Workers AI | Generates promotional images using FLUX.1 Schnell. |
| Google Drive | Stores the generated promotional images. |
| Gmail | Sends content for human approval and handles approval notifications. |
| Google Sheets | Stores approved posts in the content calendar. |

n8n was selected because it provides a visual, low-code environment for connecting AI models, forms, APIs, and external services. This made it suitable for building an automated workflow without developing a complete backend application.



## 7. How to Set Up and Run the Project

### Requirements

Before running the workflow, you need:

- An n8n Cloud account.
- Access to a Google account.
- A Google Gemini API key.
- A Cloudflare account with Workers AI access.
- A Cloudflare API token with the required permissions.
- Google Drive access.
- Google Sheets access.
- Gmail access.

### Step 1: Download the Repository

Clone the GitHub repository:

```bash
git clone https://github.com/Iqrajan2024/p1-social-media-agent.git
```

Open the downloaded project folder.

### Step 2: Open n8n Cloud

Log in to your n8n Cloud account.

Create a new workflow or open the workflow area.

### Step 3: Import the Workflow

1. Open the workflows folder in the repository.
2. Locate `social-media-agent.json`.
3. In n8n, select the option to import a workflow from a file.
4. Select the downloaded JSON file.
5. Wait for the workflow to load.

### Step 4: Configure Credentials

Connect the required services inside n8n.

Configure:

- Google Gemini credentials.
- Google Drive credentials.
- Google Sheets credentials.
- Gmail credentials.
- Cloudflare authentication.

### Step 5: Run the Workflow

Open the main workflow.

Use the form trigger to submit a topic or idea.

The workflow will generate the posts, validate them, create an image, and send the content for human approval.

Follow the approval or rejection process to complete the workflow.

---

## Decisions Taken

1. **Workflow Platform:** n8n was selected to build the automation workflow because it supports visual workflow design, integrations, conditional logic, and human approval steps.

2. **AI Content Generation:** Google Gemini was selected to generate platform-specific LinkedIn, X, and Instagram posts from a single topic while following the CSS brand voice.

3. **Brand Voice:** A manually prepared `voice.md` file was used as the reference for the system prompt. This keeps the generated content aligned with CSS's student-focused identity and communication style.

4. **Content Validation:** Python validation nodes were added to check post length, hashtag counts, banned words, empty content, and calls to action. Invalid drafts are sent for one regeneration attempt.

5. **Image Generation:** Cloudflare Workers AI FLUX.1 Schnell was selected to generate promotional images based on the topic and generated content.

6. **Human Approval:** Gmail was integrated to send drafts and images for human review. Content is not added to the content calendar until it receives approval.

7. **Revision Handling:** If content is rejected, the workflow collects human feedback and regenerates the posts. The reviewer can also choose whether the promotional image should be regenerated or the existing image should be reused.

8. **Content Storage:** Google Sheets was selected as the content calendar to store approved posts and their associated image links.

9. **Security:** API tokens and service credentials are stored using n8n credentials rather than hard-coded into workflow nodes or committed to GitHub.

10. **Evaluation:** A separate evaluation workflow was created to test the agent on 10 topics and measure automated validation and manual content quality.