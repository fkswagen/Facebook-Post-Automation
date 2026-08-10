# n8n Facebook Post Automation for Homestay Content

This project automates Facebook post creation and publishing with `n8n` running in Docker.
It reads content rows from Google Sheets, optionally generates Thai captions with OpenRouter, fetches images from Google Drive, and publishes the final post through the Facebook Graph API.

## Features

- Read pending content rows from Google Sheets
- Reuse an existing caption or generate a new one with AI
- Search Google Drive folders based on a sheet value
- Download and upload multiple images to Facebook
- Publish a Facebook post with attached media
- Update the processed row back to `completed`

## Workflow Summary

1. A manual trigger starts the workflow in n8n.
2. Google Sheets rows are loaded.
3. Only rows with `status = pending` continue.
4. If `caption` already exists, the workflow uses it.
5. If `caption` is empty, OpenRouter generates one and writes it back to Google Sheets.
6. The workflow searches a Google Drive folder using the value in the `image` column.
7. All matching images inside that folder are downloaded.
8. Each image is uploaded to Facebook as unpublished media.
9. A Facebook feed post is created with the final caption and attached media.
10. The Google Sheets row is updated to `status = completed`.

## Architecture

```text
Manual Trigger
  -> Google Sheets
  -> Filter Pending Rows
  -> Caption Exists?
     -> Yes: Continue
     -> No: Generate Caption with OpenRouter -> Update Sheet
  -> Search Google Drive Folder
  -> Download Images
  -> Upload Images to Facebook
  -> Create Facebook Post
  -> Update Row Status
```

## Tech Stack

- n8n
- Docker
- Google Sheets API
- Google Drive API
- OpenRouter
- Facebook Graph API

## Prerequisites

Before running the workflow, you need:

- Docker and Docker Compose
- An n8n instance running locally
- A Google Sheets OAuth credential in n8n
- A Google Drive OAuth credential in n8n
- A Facebook Graph API credential with permission to publish to your page
- An OpenRouter API key configured in n8n

## Required Google Sheet Columns

The workflow expects a sheet with these columns:

| Column | Required | Description |
| --- | --- | --- |
| `id` | Yes | Unique identifier used when updating the row |
| `caption` | No | Existing Facebook caption; AI generates one if empty |
| `image` | Yes | Folder name or lookup value used to find images in Google Drive |
| `status` | Yes | Must be `pending` for the workflow to process the row |
| `publish_at` | No | Reserved for future scheduling logic |
| `Scope` | No | Extra context used to guide AI caption generation |

## Local Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/fkswagen/Facebook-Post-Automation.git
   cd Facebook-Post-Automation
   ```

2. Start n8n:

   ```bash
   docker compose up -d
   ```

3. Open n8n:

   ```text
   http://localhost:5678
   ```

4. Import the workflow file:

   ```text
   HomestayPost.json
   ```

5. Replace the public placeholders in the imported workflow before running it:

| Placeholder | What to replace it with |
| --- | --- |
| `YOUR_GOOGLE_SHEET_ID` | Your Google Sheets document ID |
| `YOUR_GOOGLE_DRIVE_FOLDER_ID` | The parent Google Drive folder used for image lookup |
| `YOUR_FACEBOOK_PAGE_ID` | Your Facebook page ID |
| `YOUR_CONTACT_PHONE` | Your public contact phone number |
| `YOUR_PRIMARY_PAGE` | Your main Facebook page path or username |
| `YOUR_SECONDARY_PAGE` | Your secondary Facebook page path or username |
| `YOUR_BUSINESS_NAME` | Your business name |
| `YOUR_PROVINCE` | Your province or area |
| `YOUR_LOCATION` | The location line appended to the generated caption |

6. Create the required credentials inside n8n:

- `Google Sheets OAuth2 API`
- `Google Drive OAuth2 API`
- `Facebook Graph API`
- `OpenRouter API`

7. Reconnect the imported nodes to your own credentials before running the workflow.

## Usage

1. Add or update a row in Google Sheets.
2. Set `status` to `pending`.
3. Leave `caption` empty if you want AI to generate it.
4. Make sure `image` points to the correct Google Drive folder lookup value.
5. Run the workflow manually in n8n.
6. Verify the Facebook post was published.
7. Confirm the row status changed to `completed`.

## Screenshots

### Workflow

![Workflow](./Screenshots/Facebook%20Post%20Automation.png)

### Post Result

![Post Result](./Screenshots/Post%20result.png)

## Configuration Notes

This workflow currently includes business-specific logic and content, such as:

- Thai caption instructions for a homestay business
- A fixed CTA in Thai
- Hardcoded phone number and Facebook links
- Business-specific hashtags

If you want to reuse this workflow for another business, replace those values with your own content and branding.

## Environment Variables

The repository includes an `.env.example` file as a reference for the main external services.
It includes placeholder values for Facebook, Google, OpenRouter, and optional business-specific settings.
However, the current workflow depends primarily on credentials configured inside n8n, not only environment variables.

## Limitations

- The current trigger is manual, not scheduled
- The workflow assumes a fixed Google Sheet schema
- The AI prompt is tailored for Thai homestay marketing content
- The configured model uses `openrouter/free`, which may vary in availability or output quality

## Security

- The included `HomestayPost.json` has been sanitized for public sharing
- Keep all real API keys, tokens, private sheet IDs, folder IDs, and page IDs out of version control
- Reconnect imported nodes to your own n8n credentials after importing the workflow
- Sanitize future n8n exports again before publishing updates to a public repository

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
