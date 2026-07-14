# Serverless CRUD API (Lambda + API Gateway + DynamoDB)

A fully serverless REST-style API with no servers to patch, provision, or scale manually — built to contrast directly with the EC2-based web tier project and understand when each architecture actually makes sense.

## Architecture

```mermaid
graph LR
    Client((Client / curl / browser))
    APIGW[API Gateway<br/>HTTP API: items-api<br/>ANY /items]
    Lambda[Lambda Function<br/>items-api-function<br/>Python 3.13]
    DDB[(DynamoDB<br/>Table: Items<br/>PK: id)]

    Client -->|HTTPS request| APIGW
    APIGW -->|invoke| Lambda
    Lambda -->|read/write| DDB
    DDB -->|item data| Lambda
    Lambda -->|JSON response| APIGW
    APIGW -->|HTTPS response| Client
```

## What it does

A public HTTPS endpoint accepts GET requests (list all items) and POST requests (create a new item) at `/items`. API Gateway routes both to a single Lambda function, which reads from or writes to a DynamoDB table depending on the HTTP method, and returns JSON. There's no EC2 instance, no server process running continuously — compute only exists for the milliseconds it takes to handle each request.

## Design decisions

**DynamoDB over RDS for this use case.** Chose a NoSQL table with just a partition key (`id`) rather than a fixed relational schema, since the data model here (arbitrary named items) doesn't need joins or complex queries — a good fit for DynamoDB's on-demand, schemaless design, and it scales to zero cost when idle, unlike a relational database that bills per hour whether or not it's queried.

**HTTP API over REST API in API Gateway.** API Gateway offers two integration styles; chose the newer, simpler HTTP API type since this project didn't need REST API's more complex features (request validation, API keys, usage plans) — HTTP API is lower latency and lower cost for a simple pass-through to Lambda.

**Single Lambda function routing by HTTP method, rather than one function per operation.** Kept GET and POST logic in one function, branching on `event['requestContext']['http']['method']`, to keep the example focused — in a larger real system, this is a deliberate trade-off (one function is simpler to deploy; separate functions per route give finer-grained IAM permissions and independent scaling).

**Verified the Lambda function in isolation before adding the API layer.** Tested the function directly in the Lambda console with a simulated API Gateway payload before wiring up API Gateway at all — this isolates whether a bug is in the Lambda logic/DynamoDB permissions versus the API Gateway integration, a debugging habit that matters more as systems get more layers.

## IAM approach

The Lambda function's execution role has the `AmazonDynamoDBFullAccess` managed policy attached. Noting deliberately here (not glossing over it): in a production system this would be scoped down to just the specific actions (`GetItem`, `PutItem`, `Scan`) and specific table ARN this function actually needs, following least-privilege — using the broad managed policy here was a conscious simplification for a learning exercise, not a production pattern.

## Verification

Confirmed the full request path worked end-to-end two ways: a browser GET request against the API's invoke URL returned the JSON item list, and a `curl POST` from a local terminal successfully created a new item — then the browser GET was re-run and showed the new item present, proving data persisted through DynamoDB and wasn't just an in-memory echo.

## Cost note

DynamoDB (25GB storage + throughput) and Lambda (1M requests/month) are AWS "Always Free" tier, not just free for 12 months. API Gateway HTTP APIs are free for 1M calls/month during the account's first 12 months. At the request volumes used for testing, this project ran at effectively zero cost.
