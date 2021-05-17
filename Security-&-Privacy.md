# Security & Privacy

## API authentication

We added authentication to the telemetry service's sensitive endpoints, like /drop and /data.

Public endpoints like /record remain unauthenticated.

Every API key also has an expiration date, after which it will no longer be valid for authenticating with the API.