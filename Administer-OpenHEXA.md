# Security

## Two Factor Authentication
By default, users can log in only a username and password. This is not secure, and we recommend enabling the two factor authentication method. In order to do so, create a feature flag with the code `two_factor` and add it to your users (or globally if you want to enable it for all users).

The two factor authentication is based on a code sent to the user's email address. The user will be prompted to enter this code after entering their username and password.

We recommend at least the administrators of the platform have the two factor enabled.