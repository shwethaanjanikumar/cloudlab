# Lab 2.2 – Keycloak SAML Configuration

## Objective
Configure Keycloak as a SAML Identity Provider and verify authentication using a Python Flask Service Provider.

## Work Performed
- Created and enabled a SAML client in the `instasafe-lab` realm.
- Configured email and groups attribute mappers.
- Configured the Flask SAML Service Provider on port 9090.
- Connected Flask to Keycloak.
- Tested authentication using `testuser`.
- Removed the `role_list` client scope to resolve duplicate Role attributes.

## Observations
- Keycloak successfully redirected the user to Flask.
- SAML response validation was successful.
- Username extracted: `testuser`.
- Attributes received: `email` and `groups`.
- Callback returned HTTP 200.

## SSO Troubleshooting
If a customer reports an Attribute Error during SSO, check the attribute mapper configuration under:

**Clients > InstaSafe SP Simulation > Client scopes > Mappers**

Verify the email and groups attribute names and check for duplicate or conflicting attributes in assigned client scopes.

## Result
Successfully configured and tested SAML authentication between Keycloak and the Python Flask Service Provider.
