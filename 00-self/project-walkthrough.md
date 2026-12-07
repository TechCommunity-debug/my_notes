# Project Walkthrough

## What tech stack you used in your Angular project?

- JS, TS.
- HTML & CSS of UI.
- JEST for unit testing.
- Cypress & Cucumber for e2e testing.
- ESLint for linting.

---

## Extra libraries used in your Angular project?

- Angular Material.
- RxJS.
- Lodash.

---

## How authentication is implemented in your project?

- The project uses **_OAuth 2.0_** for authentication
- With a centralized **_AuthorizationService_** that handles token management.

### Core Authentication Components

1. **_AuthorizationService_**: The main service responsible for authentication located in `authorization.service.ts`. This service:
   - Manages OAuth token acquisition, storage, and refresh
   - Supports different grant types including "password" and "EHR" flows.
   - Handles token expiration and refresh logic.
2. **_Token Storage_**:
   - Tokens are stored in the browser's sessionStorage with the key `'AUTH_API_TOKEN'`.
   - The token state includes the actual token response, expiration time, and refresh token expiration time.
3. **_Token Structure_**:
   - Tokens follow standard OAuth format with **_access_token_**, **_refresh_token_**, **_expires_in_**, etc.
   - JWT tokens are used, which can be parsed to extract claims like tenant information.

### Authentication Flow

**_Token Acquisition_**:

- Checks if a valid token exists in sessionStorage.
- If not, or if expired, requests a new token using the provided OAuth config.
- If the token is expired but refresh token is valid, performs a token refresh.
- If refresh token is expired, redirects to a token-expired page.

**_Token Refresh_**:

- Implemented in the `retrieveToken` method.
- Uses `refresh_token` to get a new `access_token` without requiring re-authentication.
- Tracks refresh token expiration to handle complete session timeout.

**_Integration with HTTP Requests_**:

- The `OmnibusService` integrates with the `AuthorizationService` to add authorization headers to requests.
- Authorization headers are formatted as `Bearer {token}`.

### FHIR Integration

The authentication system is tightly integrated with FHIR services:

- **_FhirDataService_**:
  - Tracks token state for FHIR server communication
  - Has its own token expiration logic.
  - Redirects to a token-expired page when the session is completely expired.
- Smart-on-FHIR Authentication:
  - The system supports SMART launch context for FHIR applications.
  - Uses **_`FHIR.oauth2.ready`_** for **_SMART authentication_**.

### Configuration

- Authentication configuration is typically provided through environment variables:
  - OAuth URLs for token and refresh endpoints
  - Client IDs
  - Grant types
  - Scopes.

```js
const oAuth = {
  url: {
    token: "${TEST_OAUTH_URL_TOKEN}",
    refresh: "${TEST_OAUTH_URL_REFRESH}",
  },
  params: {
    grantType: "${TEST_OAUTH_GRANT_TYPE}",
    clientId: "${FHIR_OAUTH_CLIENT_ID}",
    username: "${TEST_OAUTH_USERNAME}",
    password: "${TEST_OAUTH_PASSWORD}",
    scope: "${TEST_OAUTH_SCOPE}",
  },
  appName: "behavioral-health",
};
```

### Session Expiration Handling

- When a session expires:
  - The system removes tokens from sessionStorage.
  - Redirects to a `/token-expired` route.
  - Shows a token expired component with relaunch options.

### Multi-Tenant Support

- The authentication system supports multi-tenancy:
  - The `getTenantFromToken` method extracts tenant information from the JWT token.
  - This is used by services like `ConfigApiService` to fetch tenant-specific configuration.

### Summary

- The authentication implementation is a comprehensive OAuth 2.0 solution with:
  - Token management (acquisition, storage, refresh).
  - Session expiration handling.
  - FHIR server integration.
  - Support for different authentication flows.
  - Multi-tenant capabilities.

**_This approach ensures secure access to backend services while providing a smooth user experience with automatic token refresh and graceful session expiration handling._**
