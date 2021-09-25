
## S3 (_AWS S3 Pricing_)

| S3 Standard general-purpose storage for any type of data, typically used for frequently accessed data      | Storage pricing |
| ----------- | ----------- |
| First 50 TB/Month      | $0.023 per GB       |
| Next 450 TB/Month   | $0.022 per GB        |
| Over 500 TB/Month	| $0.021 per GB |

As part of the AWS Free Tier, you can get started with Amazon S3 for free. Upon sign-up, new AWS customers receive 5GB of Amazon S3 storage in the S3 Standard storage class; 20,000 GET Requests; 2,000 PUT, COPY, POST, or LIST Requests; and 15GB of Data Transfer Out each month for one year.

# CloudFront (_AWS CloudFront Pricing_)

## Free Tier

* 50 GB of data transfer out
* 12 months free
* 2,000,000 HTTP or HTTPS Requests
* 2,000,000 CloudFront Function Invocations
* Each month for one year

## On-demand

Amazon CloudFront charges traffic served based on the following dimensions:
Data Transfer Out (Internet/Origin)
HTTP/HTTPS Requests

### Regional Data Transfer Out to Internet (per GB)

|Per Month 	| United States, Mexico, & Canada |
| ----------- | ----------- |
| First 10TB	| $0.085 |
| Next 40TB	| $0.080 |
| Next 100TB	| $0.060 |

### Request Pricing for All HTTP Methods (per 10,000)

| Request | United States, Mexico, & Canada|
| ----------- | ----------- |
| HTTP requests	| $0.0075 |
| HTTPS requests	| $0.0100 |

# AppSync (_AWS AppSync Pricing_)

A blog application has 50,000 monthly active users that each perform 100 searches. These searches generate 5,000,000 AppSync query operations per month, with an average response size of 3 kilobytes (KB).

* Query operation charges	5 million x .00 per million operations= 0.00
* Data transfer charges	3 KB x 5 million = 15 million KB = 14.3 GB * .09 = .29
* Total AppSync charges	0.00 + .29 = 1.29

The Free Tier offers the following monthly usage levels at no charge for 12 months after you sign up for an AWS account.

* 250,000 query or data modification operations
* 250,000 real-time updates
* 600,000 connection-minutes

Use beyond these levels is billed at the published rates. The AWS AppSync Free Tier automatically expires after 12 months.

# Lambda (_AWS Lambda Pricing_)

If you allocated 512MB of memory to your function, executed it 3 million times in one month, and it ran for 1 second each time, your charges would be calculated as follows:

## Monthly compute charges

The monthly compute price is $0.00001667 per GB-s and the free tier provides 400,000 GB-s.
Total compute (seconds) = 3M * (1s) = 3,000,000 seconds
Total compute (GB-s) = 3,000,000 * 512MB/1024 = 1,500,000 GB-s
Total compute – Free tier compute = Monthly billable compute GB- s
1,500,000 GB-s – 400,000 free tier GB-s = 1,100,000 GB-s

**Monthly compute charges = 1,100,000 * .00001667 = 8.34**

## Monthly request charges

The monthly request price is $0.20 per 1 million requests and the free tier provides 1M requests per month.
Total requests – Free tier requests = Monthly billable requests
3M requests – 1M free tier requests = 2M Monthly billable requests

**Monthly request charges = 2M * .2/M = .40**

Total monthly charges
Total charges = Compute charges + Request charges = $18.34 + $0.40 = $18.74 per month

# DynamoDB (_AWS DynamoDb Pricing for On-Demand Capacity_)

When you select on-demand capacity mode for your DynamoDB table, you pay only for the reads and writes your application performs. You can make API calls as needed without managing throughput capacity on the table. DynamoDB handles the management of hardware resources to accommodate your workload with consistent, low-latency performance. DynamoDB charges one write request unit for each write (up to 1 KB) and two write request units for transactional writes. For reads, DynamoDB charges one read request unit for each strongly consistent read (up to 4 KB), two read request units for each transactional read, and one-half read request unit for each eventually consistent read. See Read Consistency for more details.

| Charge Type	| Price       |
| ------------- | ----------- |
| Write request units	| $1.25 per million write request units |
| Read request units	    | $0.25 per million read request units  |



# References

AWS AppSync Pricing. Amazon. (n.d.). Retrieved September 25, 2021, from https://aws.amazon.com/appsync/pricing/. 
AWS CloudFront Pricing. (n.d.). Retrieved September 25, 2021, from https://aws.amazon.com/cloudfront/pricing/. 
AWS DynamoDb Pricing for On-Demand Capacity (n.d.). Retrieved September 25, 2021, from https://aws.amazon.com/dynamodb/pricing/
AWS Lambda Pricing. (n.d.). Retrieved September 25, 2021, from https://aws.amazon.com/lambda/pricing/
AWS S3 Pricing. Amazon. (n.d). Retrieved September 25, 2021, from https://aws.amazon.com/s3/pricing/


