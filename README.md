# Automatic EC2 Snapshot Backup Using AWS Lambda, EventBridge & SNS

This project automatically creates EBS snapshots of all EC2 instances using an AWS Lambda function.
The Lambda is triggered every 3 minutes using an EventBridge schedule rule, and SNS sends emailnotifications each time a snapshot is created.

--- 

# ➤ Architecture
![Architecture](./pictures/architecture.jpeg)

---

# ➤ Project Overview

- Automatically take snapshots of all available EC2 instance volumes

- Run the automation every 3 minutes

- Notify the user through SNS (Email/SMS)

- Fully serverless workflow

---

# ➤ Steps to Implement
## ➤ Step 1: Create Lambda Function

- Go to AWS Lambda → Create Function

- Choose Author from scratch

- Function name: volume-bkp

- Runtime: Python

- Create the function

![Lambda Function](./pictures/1.png)



---

## ➤ Step 2: Add Snapshot Code to Lambda
- Open the Lambda function

- Paste your Python code
```
import boto3
 
def lambda_handler(event, context):
    regions = []
 
    # Get a list of all regions
    ec2_client = boto3.client('ec2')
    regions_response = ec2_client.describe_regions()
    for region in regions_response['Regions']:
        regions.append(region['RegionName'])
 
    snapshots_created = []
 
    # Iterate through each region
    for region in regions:
        print(f"Processing region: {region}")
        ec2 = boto3.client('ec2', region_name=region)
 
        # Get all volumes in 'in-use' state
        volumes = ec2.describe_volumes(Filters=[{'Name': 'status', 'Values': ['in-use']}])['Volumes']
 
        for volume in volumes:
            volume_id = volume['VolumeId']
            print(f"Creating snapshot for Volume: {volume_id}")
 
            # Create a snapshot
            try:
                snapshot = ec2.create_snapshot(
                    VolumeId=volume_id,
                    Description=f"Snapshot of {volume_id} from region {region}"
                )
                snapshots_created.append({
                    "Region": region,
                    "VolumeId": volume_id,
                    "SnapshotId": snapshot['SnapshotId']
                })
                print(f"Snapshot created: {snapshot['SnapshotId']}")
            except Exception as e:
                print(f"Error creating snapshot for volume {volume_id} in region {region}: {str(e)}")
 
    return {
        "statusCode": 200,
        "body": f"Snapshots created: {snapshots_created}"
    }
```

- Click Deploy

![Lambda Function](./pictures/2.png)


---

## ➤ Step 3: Create IAM Role for Lambda
The IAM role allows Lambda to interact with EC2 to create snapshots securely.
- Go to IAM → Roles → Create Role

- Select Lambda as trusted entity Attach permissions

- Save

![IAM Role for Lambda](./pictures/3.png)


---

## ➤ Step 4: Adjust Lambda Timeout And Attach IAM role

- Go to Lambda → Configuration → General Configuration

- Edit timeout

- Set: **Timeout = 1 minute 30 seconds**

Increasing timeout ensures Lambda has enough time to scan all EC2 instances and create snapshots.

- Attach the IAM role created earlier to the Lambda function

- Save changes

![Lambda → Configuration](./pictures/4.png)


---

## ➤ Step 5: Create SNS Topic
SNS sends email notifications every time a new snapshot is taken.
- Go to SNS → Create Topic

- Topic type: Standard

    ![SNS](./pictures/5-1.png)

- Topic name: ec2-snapshot-alerts

- Create subscription:

    - Protocol: Email

    - Add your email

    - Confirm the subscription (from inbox)



![SNS](./pictures/5-2.png)

![SNS](./pictures/5-3.png)

--- 

## ➤ Step 6: Create EventBridge Rule (Schedule Trigger)
EventBridge is the scheduler that triggers Lambda automatically every 3 minutes.

- Go to Amazon EventBridge → Create Rule

![EventBridge](./pictures/6-1.png)


- Rule name: ec2-bkp-rule

![EventBridge](./pictures/6-2.png)

- Choose Schedule Rule

- Set frequency: rate(3 minutes)

![EventBridge](./pictures/6-3.png)


- Next

- Select Target: SNS Topic

- Create New Role

![EventBridge](./pictures/6-4.png)

- Next

- Click Create Rule

---

## ➤ Step 7: Add Trigger to Lambda

- Go to Lambda → Triggers

- Click Add Trigger

![Trigger](./pictures/7-1.png)


- Select Source = EventBridge

- Choose existing rule: ec2-bkp-rule

- Add trigger

![Trigger](./pictures/7-2.png)


---

## ➤ Step 8: Verification

- Go to: EC2 → Snapshots

- You will see Lambda-created snapshots for all available EC2 instance volumes

![Verification](./pictures/8-1.png)


- Check your Email
    - SNS will send a notification every 3 minutes when a new snapshot is created

![Verification](./pictures/8-2.png)

This confirms that your automation (EventBridge → Lambda → EC2 → SNS) is working end-to-end.

---

## ➤ Troubleshooting

| Issue | Cause / What to Check | Fix / Solution |
|-------|-------------------------|----------------|
| **Not receiving SNS Email/SMS** | Subscription not confirmed, incorrect email/phone, SNS blocked the message | Confirm subscription, check spam folder, verify phone format, enable SMS for your region |
| **Lambda timed out** | Too many EC2 volumes, insufficient timeout | Increase Lambda timeout (1–2 mins), optimize code, check CloudWatch logs |
| **Snapshots not created** | Missing IAM permissions or no attached EBS volumes | Add EC2 + Snapshot permissions, ensure instances have EBS volumes |
| **EventBridge rule not triggering** | Rule disabled or incorrect target | Enable rule, select the correct Lambda target, check EventBridge invocation metrics |
| **Too many snapshots / high cost** | Snapshot created every 3 minutes increases storage cost | Add retention policy, delete old snapshots, reduce frequency, or use DLM |

---

# ➤ Summary
This project provides a fully automated and serverless solution for backing up all EC2 instances using AWS services. A Python-based Lambda function scans every EC2 instance, identifies attached EBS volumes, and creates snapshots automatically. The entire process is triggered every 3 minutes through an EventBridge schedule rule, ensuring continuous and consistent backups without any manual involvement. <br> Additionally, SNS is integrated to send real-time email notifications to the user each time a snapshot is created, offering full visibility into the backup process. With proper IAM permissions and minimal setup, this system delivers a reliable, hands-off snapshot automation workflow ideal for cloud backup and disaster recovery strategies.

---