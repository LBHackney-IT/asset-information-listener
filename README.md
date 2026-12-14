# asset-information-listener

SQS-triggered AWS Lambda function (.NET 10) that listens for Tenure and Accounts domain events and keeps the `Assets` DynamoDB table synchronized with tenure details and account payment references.

## Tech stack

- **Runtime & Framework**: .NET 10 (`net10.0`, C#) running on AWS Lambda (`dotnet10` runtime)
- **Messaging & Triggers**: AWS SQS FIFO queue (`assetqueue.fifo`) and Dead Letter Queue (`assetdeadletterqueue.fifo`), subscribed to Tenure and Accounts AWS SNS topics
- **Persistence**: AWS DynamoDB (`Assets` table) via `Hackney.Core.DynamoDb` and `Hackney.Shared.Asset`
- **Observability & Configuration**: AWS X-Ray tracing (`AWSXRayRecorder.Handlers.AwsSdk`), AWS SSM Parameter Store, CloudWatch Dashboard, and CloudWatch DLQ Alarm (`All_DLQ_Alarms_Topic`)
- **Infrastructure & Deployment**: Serverless Framework (`AssetInformationListener/serverless.yml`), Terraform (`terraform/development`, `terraform/staging`, `terraform/production`), CircleCI (`.circleci/config.yml`), Docker & Docker Compose
- **Testing & Quality**: xUnit, TestStack.BDDfy, Moq, FluentAssertions, AutoFixture, Coverlet, `Microsoft.CodeAnalysis.NetAnalyzers`

## Event types

This service is an SQS-triggered Lambda function (`AssetInformationListener.SqsFunction::FunctionHandler`) and exposes no HTTP endpoints.

| Event Type | Source / Trigger | Request (Model) | Response (Model) | Summary |
| --- | --- | --- | --- | --- |
| `TenureCreatedEvent` | SQS (`assetqueue.fifo` ← Tenure SNS topic) | `EntityEventSns` | N/A (`Task`; updates `Asset` / `AssetDb` in DynamoDB) | Handled by `UpdateAssetWithTenureDetails`. Fetches the tenure (`TenureResponseObject`) from the Tenure API by `EntityId`, loads the corresponding `Asset` from DynamoDB by `tenure.TenuredAsset.Id`, sets `asset.Tenure` (`Id`, `PaymentReference`, `Type`, `StartOfTenureDate`, `EndOfTenureDate`), and saves the asset. |
| `TenureUpdatedEvent` | SQS (`assetqueue.fifo` ← Tenure SNS topic) | `EntityEventSns` | N/A (`Task`; updates `Asset` / `AssetDb` in DynamoDB) | Handled by `UpdateAssetWithTenureDetails`. Refreshes `asset.Tenure` on the matching `Asset` record in DynamoDB using the latest `TenureResponseObject` from the Tenure API. |
| `AccountCreatedEvent` | SQS (`assetqueue.fifo` ← Accounts SNS topic) | `EntityEventSns` | N/A (`Task`; updates `Asset` / `AssetDb` in DynamoDB) | Handled by `UpdateAccountDetailsOnAssetTenure`. Fetches the account (`AccountResponseObject`) from the Account API by `EntityId`, fetches the tenure (`TenureResponseObject`) from the Tenure API by `account.TargetId`, loads the `Asset` from DynamoDB, and updates `asset.Tenure.PaymentReference` if it differs from `account.PaymentReference`. |

Unknown event types raise an `ArgumentException` in `UseCaseFactory.CreateUseCaseForMessage`, and missing records raise `EntityNotFoundException<T>`. Unhandled exceptions are logged and rethrown so AWS SQS retries delivery (up to `maxReceiveCount = 3`) before moving failed messages to `assetdeadletterqueue.fifo`.

## Linked repositories

| Repository | Summary |
| --- | --- |
| [asset-information-api](https://github.com/LBHackney-IT/asset-information-api) | Public HTTP API for reading and writing asset records in the `Assets` DynamoDB table and publishing asset domain events. |
| [asset-shared](https://github.com/LBHackney-IT/asset-shared) | NuGet package (`Hackney.Shared.Asset`) providing shared asset domain models, DynamoDB persistence models (`AssetDb`), and mapping factories. |
| [tenure-api](https://github.com/LBHackney-IT/tenure-api) | Source API queried for tenure details (`TenureResponseObject`) and publisher of Tenure SNS events. |
| [tenure-shared](https://github.com/LBHackney-IT/tenure-shared) | NuGet package (`Hackney.Shared.Tenure`) providing shared tenure boundary response contracts used by the listener. |
| [account-api](https://github.com/LBHackney-IT/account-api) | Source API queried for account details (`AccountResponseObject`) and publisher of Account SNS events. |
| [lbh-core](https://github.com/LBHackney-IT/lbh-core) | Shared `Hackney.Core.*` NuGet packages (DynamoDB, HTTP gateway, logging, SNS, and testing fixtures) consumed by this service. |
| [aws-hackney-common-terraform](https://github.com/LBHackney-IT/aws-hackney-common-terraform) | Common Terraform modules, including the CloudWatch listener dashboard module referenced by the environment Terraform configs. |

## Data sources and external dependencies

| Source | Summary |
| --- | --- |
| AWS DynamoDB (`Assets` table) | Read and updated via `DynamoDbAssetGateway` (`IDynamoDBContext`) using `AssetDb` models from `Hackney.Shared.Asset`. |
| Tenure Information API | Queried via `TenureInfoApiGateway` (`GET {TenureApiUrl}/tenures/{id}`) using `IApiGateway`, configured via SSM parameters `TenureApiUrl` and `TenureApiToken`. |
| Account API | Queried via `AccountApi` (`GET {AccountApiUrl}/accounts/{id}`) using `IApiGateway`, configured via SSM parameters `AccountApiUrl` and `AccountApiToken`. |
| AWS SQS & SNS | Terraform provisions `assetqueue.fifo` and `assetdeadletterqueue.fifo` with KMS encryption, subscribes `assetqueue.fifo` to the Tenure and Accounts SNS topics, and configures a CloudWatch DLQ alarm targeting `All_DLQ_Alarms_Topic`. |
| AWS SSM Parameter Store | Supplies runtime API URLs/tokens, SNS topic ARNs for subscriptions, and the `/sqs-queue/{stage}/asset/arn` trigger parameter consumed by `serverless.yml`. |

## Contributing

See [CONTRIBUTION.md](./CONTRIBUTION.md) for instructions on building, running locally, testing, and the CI/CD workflow.

## Contacts

- **Housing product team** at [mmh-project-team@hackney.gov.uk](mailto:mmh-project-team@hackney.gov.uk)
