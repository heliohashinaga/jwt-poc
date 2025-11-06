# jwt-poc
Example of generating and validating a JWT token from URL query parameters.

## 📌 Purpose
In scenarios where it's not possible to send JWT tokens via HTTP headers—such as when sharing access through a clickable link—this proof of concept allows secure token transmission and validation using query strings.

> ⚠️ Important: This approach is intended for testing and controlled environments. Avoid using query-based tokens in production without proper security measures (e.g., HTTPS, short token expiration, and strict validation).

## 🔧 Settings
Add the following section to your appsettings.json file:
```json
{
  "Jwt": {
    "Key": "",
    "Issuer": "",
    "Audience": ""
  }
}
```
### Environment Variables
You can also configure these values using environment variables:

| Variable        | Description                       |
|-----------------|-----------------------------------|
| `Jwt__Key`      | Secret key used to sign the token |
| `Jwt__Issuer`   | Identifier of the token issuer    |
| `Jwt__Audience` | Identifier of the token audience  |

> ⚠️ Note: The variable names (Jwt__Key, Jwt__Issuer, Jwt__Audience) follow the hierarchical configuration convention used by .NET to map environment variables to appsettings.json.
