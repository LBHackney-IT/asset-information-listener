# Contributing to asset-information-listener

## How to build and run

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Docker](https://www.docker.com/) with Docker Compose v2 (`docker compose`)
- A GitHub Personal Access Token with `read:packages` scope exported as `LBHPACKAGESTOKEN` (required by `NuGet.Config` to restore `Hackney.*` packages from the `LBHackney-IT` GitHub Packages feed)
- Optional for local AWS Lambda debugging: `Amazon.Lambda.TestTool-10.0` (`dotnet tool install -g Amazon.Lambda.TestTool-10.0`) and `Amazon.Lambda.Tools` (`dotnet tool install -g Amazon.Lambda.Tools`)

### Restore and build

```sh
export LBHPACKAGESTOKEN=<your-github-token>
dotnet restore AssetInformationListener.sln
dotnet build AssetInformationListener.sln
```

### Run locally

The repository includes a `docker-compose.yml` defining a local DynamoDB instance (`amazon/dynamodb-local` on port `8000`) and the listener container (`asset-information-listener`).

To start local DynamoDB:

```sh
docker compose up -d dynamodb-database
```

`AssetInformationListener/Properties/launchSettings.json` configures the **Mock Lambda Test Tool** profile (`dotnet-lambda-test-tool-10.0.exe` on port `5050`) with `ENVIRONMENT=LocalDevelopment`, `DynamoDb_LocalMode=true`, `DynamoDb_LocalServiceUrl=http://localhost:8000`, and `TenureApiUrl=http://localhost:5000/api/v1/`. You can also run the Lambda test tool directly against the `AssetInformationListener` project or build the Docker image:

```sh
docker compose build asset-information-listener
```

### Package for AWS Lambda

To build the Lambda deployment zip (`./bin/release/net10.0/asset-information-listener.zip`):

```sh
cd AssetInformationListener
./build.sh
```

On Windows, run `AssetInformationListener\build.cmd`.

---

## Testing

The test project (`AssetInformationListener.Tests`) uses **xUnit**, **TestStack.BDDfy**, **Moq**, **FluentAssertions**, **AutoFixture**, and **Coverlet** for unit tests and end-to-end tests backed by DynamoDB Local and `Hackney.Core.Testing.*` fixtures.

### Run tests with Docker Compose (recommended)

This matches the CircleCI `build-and-test` job and starts DynamoDB Local automatically:

```sh
export LBHPACKAGESTOKEN=<your-github-token>
docker compose build asset-information-listener-test
docker compose run --rm asset-information-listener-test
docker compose down
```

Coverage reports are written inside the container to `./coverage` in OpenCover format.

### Run tests locally with the .NET CLI

Ensure a local DynamoDB instance is running on `http://localhost:8000` (for example via `docker compose up -d dynamodb-database`) and provide dummy AWS credentials so the AWS SDK does not attempt to query EC2 instance metadata:

```sh
export DynamoDb_LocalMode=true
export DynamoDb_LocalServiceUrl=http://localhost:8000
export AWS_REGION=eu-west-2
export AWS_ACCESS_KEY_ID=local
export AWS_SECRET_ACCESS_KEY=local

dotnet test AssetInformationListener.sln
```

---

## Development / workflow

1. Create a feature branch from `master`.
2. Both projects enforce `.editorconfig` rules and set `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` and `<CodeAnalysisTreatWarningsAsErrors>true</CodeAnalysisTreatWarningsAsErrors>`, so all compiler and analyzer warnings fail the build.
3. Open a pull request against `master`. Repository owners (`@LBHackney-IT/housing-products` in `CODEOWNERS`) are assigned for review.

### CI/CD pipeline (CircleCI)

The pipeline is defined in `.circleci/config.yml`:

- **Feature branches (excluding `master` and `release`)**:
  - `check-code-formatting`: runs `dotnet-format --check` using `mcr.microsoft.com/dotnet/sdk:10.0`.
  - `build-and-test`: builds and runs `asset-information-listener-test` via Docker Compose.
  - `preview-*-terraform`: runs `terraform plan` previews for `development`, `staging`, and `production`.
- **`master` branch**:
  - Runs `check-code-formatting` and `build-and-test`.
  - Plans and runs `terraform-compliance` for `development`, then waits for manual approval (`permit-development-release`) before running `terraform apply` and deploying the Lambda via Serverless (`deploy-to-development`).
- **`release` branch**:
  - Runs `check-code-formatting` and `build-and-test`.
  - Applies Terraform and deploys the Lambda to `staging`, then waits for manual approvals (`permit-production-terraform-release` and `permit-production-release`) before applying Terraform and deploying to `production`.
