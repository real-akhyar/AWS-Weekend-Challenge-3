# Prompt Garden

Prompt Garden is an always-on creative agent that turns three community prompt seeds into a new daily challenge and inspiration image. It runs independently every day: no visitor has to open the app or press a generate button.

**Live app:** https://5jeycq2u4idsb6hfuq2xp7fhm40mzmnj.lambda-url.us-east-1.on.aws/

## What It Creates

Each daily run stores:

- A title and creative challenge.
- The three selected prompt seeds.
- A short explanation of the remix.
- A FLUX.2 Pro inspiration image.
- The timestamp, event source, and model names used.

Visitors can use **Plant a seed for tomorrow** on the public gallery. New submissions are stored in DynamoDB, and the next scheduled run prioritizes the three newest community seeds before filling any remaining slots with built-in seeds. Submitting a seed does not manually start generation.

The public gallery shows the latest stored creation. Images remain private in S3; the gallery supplies a one-hour signed URL only when a visitor loads the page.

## Architecture

```text
EventBridge scheduled rule
          |
          v
AWS Lambda generator
  |       |          |
  |       |          +--> Azure AI Foundry FLUX.2 Pro -> S3 image
  |       +-------------> OpenAI GPT-5 mini -> daily challenge
  v
DynamoDB challenge record
          |
          v
Public Lambda Function URL -> latest Prompt Garden gallery
```

## AWS Services

- **Amazon EventBridge** schedules the daily autonomous run at `08:00 UTC`.
- **AWS Lambda** generates the daily output and serves the public gallery.
- **Amazon DynamoDB** stores challenge metadata.
- **Amazon S3** stores private generated images for 30 days.
- **AWS Secrets Manager** protects external-provider credentials.
- **Amazon CloudWatch Logs** records the scheduled execution evidence.

## Deploy

Prerequisites:

- AWS CLI and AWS SAM CLI authenticated in `us-east-1`.
- AWS Secrets Manager secret `Open_AI_key`, containing either a raw OpenAI key or `{"api_key":"..."}`.
- AWS Secrets Manager secret `prompt-garden/azure-foundry`, containing `{"api_key":"...","endpoint":"https://<resource>.services.ai.azure.com/providers/blackforestlabs/v1/flux-2-pro"}`.

```powershell
sam build
sam deploy --stack-name prompt-garden --resolve-s3 --capabilities CAPABILITY_IAM --region us-east-1
```

Get the public app URL:

```powershell
aws cloudformation describe-stacks --stack-name prompt-garden --region us-east-1 --query "Stacks[0].Outputs[?OutputKey=='AppUrl'].OutputValue" --output text
```

## Challenge Evidence

The strongest evidence is:

1. The enabled EventBridge rule and its daily cron expression.
2. A CloudWatch log line beginning `AUTONOMOUS_OUTPUT_CREATED` with `trigger_source: aws.events`.
3. A DynamoDB record showing the generated title, image key, models, and `aws.events` source.
