
# Lab 2.1 – OpenLDAP Findings

## LDAP Concepts Mapping to InstaSafe AD Sync

- **Base DN:** `dc=lab,dc=instasafe,dc=local` – Defines the root directory where InstaSafe searches for users.
- **Bind DN:** `uid=alice,ou=People,dc=lab,dc=instasafe,dc=local` – Identifies the user account used for LDAP authentication.
- **UID:** Identifies users by their usernames.
- **CN:** Stores the user's full name.
- **Mail:** Stores the user's email address.
- **OU:** Organises users and groups within the LDAP directory.

## LDAP Error 49 – Invalid Credentials

LDAP error code 49 indicates that authentication failed because the supplied credentials were invalid.

When a support engineer encounters this error during AD synchronisation, they should:

- Verify the Bind DN and password.
- Check whether the account is active or locked.
- Verify whether the password has expired.
- Review LDAP server logs for authentication errors.
- Retry authentication using `ldapwhoami` after correcting the credentials.

## Conclusion

Successfully configured OpenLDAP, created users and groups, and tested LDAP searches and authentication. Verified successful authentication and error 49 for incorrect credentials, demonstrating basic LDAP operations used in InstaSafe AD synchronisation.
