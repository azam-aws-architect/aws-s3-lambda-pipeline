# Automated AWS S3 to S3 Media Pipeline using Lambda

An automated, event-driven cloud infrastructure project that triggers an AWS Lambda function whenever a file is uploaded to a source S3 bucket, safely processes/decodes the object key, and transfers it to a destination S3 bucket.

## Architecture Overview


The pipeline follows these steps:
1. An image/file is uploaded to the source S3 bucket (`raw-media-storage-azam`).
2. S3 detects the `ObjectCreated` event and triggers the AWS Lambda function (`image-resizer-handler`).
3. The Lambda function (written in Python) extracts the bucket name and decodes the object key safely using `urllib.parse` to handle spaces/special characters.
4. Lambda uses the IAM Execution Role with `AmazonS3FullAccess` to copy the file into the destination CDN-ready bucket (`optimized-media-cdn-azam`).

## Technologies Used
- **AWS S3:** Source and Destination object storage.
- **AWS Lambda:** Serverless computing compute layer triggered by S3 events.
- **AWS IAM:** Secure execution roles and permissions policy (`AmazonS3FullAccess`).
- **CloudWatch Logs:** Monitoring, troubleshooting, and debugging pipeline execution errors.
- **Python:** Lambda function handler runtime.

## Core Lambda Function Code
```python
import json
import boto3
import urllib.parse

s3_client = boto3.client('s3')

def lambda_handler(event, context):
    DESTINATION_BUCKET = "optimized-media-cdn-azam"
    try:
        source_bucket = event['Records'][0]['s3']['bucket']['name']
        raw_key = event['Records'][0]['s3']['object']['key']
        image_key = urllib.parse.unquote_plus(raw_key)
        
        copy_source = {'Bucket': source_bucket, 'Key': image_key}
        s3_client.copy_object(
            CopySource=copy_source,
            Bucket=DESTINATION_BUCKET,
            Key=image_key
        )
        return {'statusCode': 200, 'body': json.dumps('File transferred successfully!')}
    except Exception as e:
        print(f"ERROR: {str(e)}")
        return {'statusCode': 500, 'body': json.dumps('Error transferring file')}
