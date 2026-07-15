# Building a Cloud Security Monitoring System for AWS Secret Manager
Create alerts for when your sensitive information is accessed using AWS CloudTrail, CloudWatch, and SNS.


![Image](http://nextwork.ai/charmed_brown_innocent_seal/uploads/aws-security-monitoring_reghtjy)

---

## Introducing Today's Project!

In this project, I will demonstrate building a security monitoring system on AWS. I'm doing this project to learn how to secure sensitive data and set up automated alerts. This project is divided into two stages: 

Stage 1: Set up the secret and logging — I will securely store a credential using AWS Secrets Manager, enable AWS CloudTrail to log account activity, and test if accessing your secret generates an event.

Stage 2: Set up the monitoring and alert system — I will use Amazon CloudWatch to filter those access logs and configure Amazon SNS to send you an instant email notification whenever someone accesses your secret.

### Tools and concepts

Services I used were CloudTrial, CloudWatch, Secrets Manager, Amazon Simple Notification System and S3. Key concepts I learnt include Key concepts I learnt include using AWS Secrets Manager to store credentials, AWS CloudTrail to log API activity, CloudWatch Metric Filters to track specific log events, Amazon SNS to send automated email security alerts and toubleshooting email alert.

### Project reflection

This project took me approximately 100 minutes to complete. The most challenging part was troubleshooting the notification alert to the secret access.  It was most rewarding to understand the use when to configure SNS CloudWatch and CloudTrial and the use cases for each of the two services. 

---

## Create a Secret

Secrets Manager acts as a digital vault designed specifically to protect your sensitive cloud credentials, database passwords, and API keys. You could use Secrets Manager to avoid hardcoding sensitive creditials, automatic rotation, apply strong encryption with AWS KMS and safe retrieval of creditintials using API calls.

To set up for my project, I created a secret called TopSecretInfo that contains the key "The secret is" and a value " Tech advances day by day".

![Image](http://nextwork.ai/charmed_brown_innocent_seal/uploads/aws-security-monitoring_o5p6q7r8)

---

## Set Up CloudTrail

CloudTrail is an AWS tool that record a detailed log entry every time an API call is made—including when someone attempts to view your secret! I will set up a trail to track access to the "TopSecretInfo" secret previously created.

CloudTrail categorizes events based on the level of interaction and the type of resource activity being recorded:

Management events: These show you admin actions that configure your AWS resources - creating an EC2 instance, updating a security group, or in our case, accessing a secret. We're focusing on these in our project since secret access gets recorded here.

Data events: These track high-volume actions that operate ON your resources rather than creating or configuring them - like uploading a file to S3 or running a Lambda function.

Insights events: These detect unusual patterns in your management events, like someone suddenly creating 100x more IAM users than normal.

Network activity events: These track network-related activities

### Read vs Write Activity

Read API activity involves viewing information or quering metadata without modifying any resources. For example, listing files or describing resource configurations (like running the DescribeSecret command to see a secret's metadata). Write API activity involves operations that make active changes, such as creating, deleting, or updating resources. Crucially for security, AWS also classifies retrieving the actual sensitive contents of a secret (the GetSecretValue API call) as a Write operation! For this project, we need to enable both read and write API activity.

---

## Verifying CloudTrail

I retrieved the secret in two ways: First through Secrets Manager, by accessing the secret then use the Retrieve secret value option. Second using the AWS Cloud Shell by running the command "get-secret-value"

"To analyze my CloudTrail events, I visited the Event History page in CloudTrail. I found a GetSecretValue event recorded at the time I retrieved my secret. This tells me that CloudTrail is successfully tracking and auditing all attempts to access my sensitive credentials.

![Image](http://nextwork.ai/charmed_brown_innocent_seal/uploads/aws-security-monitoring_s8t9u0v1)

---

## CloudWatch Metrics

CloudWatch Logs is a service that helps you bring together your logs from different AWS services, including CloudTrail, for visibility, troubleshooting, and analysis. It's important for monitoring because it allows you to create alerts based on specific patterns (such as someone accessing your secret), visualize trends, or trigger automated responses.

CloudTrail's Event History is useful for quick, manual checks of recent actions (up to 90 days), while CloudWatch Logs are better for setting up alerts and automated reponses to specific events, real-time metric felters to focous on specific events and long term storage of logs.

A CloudWatch metric is a data point or variable that AWS tracks over time. In our project, our metric is a counter tracking how many times your secret is accessed. When setting up a metric, the metric value represents what gets recorded when our filter spots a match in the logs. We're setting it to 1 so that each time someone accesses our secret, the counter increases by exactly one .Default value is used when gets recorded when our filter doesn't find any matches during a given time period. We're setting it to 0 so that time periods with no secret access show up as zero on our charts, rather than not showing up at all. This gives us a complete picture - we can see both when access happened AND when it didn't.

![Image](http://nextwork.ai/charmed_brown_innocent_seal/uploads/aws-security-monitoring_a9b0c1d2)

---

## CloudWatch Alarm

A CloudWatch alarm is a monitoring tool that automatically watches a specific metric over a period of time.  I set my CloudWatch alarm threshold to static setting with defined the alarm condition to be Greater/Equal 1 so the alarm will trigger when the SecretIsAccessed metric is greater than or equal to 1 in a 5-minute period.

I created an SNS topic along the way. An SNS topic is like a broadcast channel for your notifications. First, you create the channel (topic), then you invite subscribers (such as your email), and finally, you send messages to the topic. SNS automatically delivers that message to all subscribers. My SNS topic is set up to listen for alerts from your CloudWatch Alarm and instantly forward an email notification to your inbox whenever someone accesses your TopSecretInfo secret.

AWS requires email confirmation because they want to make sure the e-mail address added is the one intended to receive the alert notifications. This helps prevent spam, unauthorized data access, and accidental unsubscribes.

![Image](http://nextwork.ai/charmed_brown_innocent_seal/uploads/aws-security-monitoring_fsdghstt)

---

## Troubleshooting Notification Errors

To test my monitoring system, I intentionally exposed my secret using Retrieve secret value from AWS Secret Manager and used get-secret-value command in Amazon CloudShell. The results were not getting an alert email in both cases.

When troubleshooting the notification issues,  I first checked if CloudTrail Recorded the GetSecretValue event in the event logs. 

Then I checked if CloudTrail is correctly sending logs to CloudWatch, after that if CloudWtch metric is feltering logs correcly and performed Test Pattern by providing CloudWatch with test data to validate my metric filter.

I also troubleshot SNS using the publish message option by manually send a message to all the emails subscribed to this topic! This confirmed that all SNS subscribes in this topic are receiving the test alert.

I then focoused on CloudWatch alert. I started by manually triggering an alarm state using AWS CloudShell!, and successfully received the email alert. Then I checked the alert configuration on CloudWatch and made sure that all metric and SNS settings are correct.

I initially didn't receive an email before because the metric setting in CloudWatch was set to Average instead of Sum.

---

## Success!

I validated my system by retrieving my secret in Secrets Manager, which triggered a GetSecretValue event in CloudTrail. This event was sent to CloudWatch Logs, where my metric filter matched it, tripped the alarm, and sent a notification email to my inbox via SNS.

![Image](http://nextwork.ai/charmed_brown_innocent_seal/uploads/aws-security-monitoring_ageraergearge)

---

## Comparing CloudWatch with CloudTrail Notifications

In a project extension, I configured SNS notifcation delivery in CloudTrail trail. This allows SNS to send alert email everytime the secret is accessed, which is different from CloudWatch.

After enabling CloudTrail SNS notifications, my inbox recieved multiple alerts from AWS Notifications with a similar subject realted to CloudTrail validation message. In terms of the usefulness of these emails, I think this can be useful in a case where a secret needs to be kept absolutely private and only in rare cases should be exposed or accessed.

![Image](http://nextwork.ai/charmed_brown_innocent_seal/uploads/aws-security-monitoring_d7e8f9g0)

---

---

