Each user should have exactly one user account, which may have associated multiple logins (credentials for authentication). The account must have a unique email address. An account may have at most one login for each authentication service/option available.

- Local login uses an email address (the same one associated with the account) and a password.
- External logins use external authentication services (like CAS or OAuth).

### Registration

- Local registration allows anyone with a valid email address to create an account. The address is verified in the process as the ReCodEx sends the verification token (link) via email. This option is considered vulnerable and disabled by default.
- External registration is embedded in the authentication process. A new account is created if the external authentication process is completed successfully.

### Other ways to get an account

For special cases, when a user cannot be authenticated externally and local registration is disabled, a teacher may send a user *an invitation* (Group Students page > Add Student > Invite to Register). This requires the teacher to fill in basic user data and a link with a one-time token is sent to the provided email address. The link leads to a page where the new user can fill in the new password for the local account. After creation, the invited user is also instantly added into the group (as a student) from which the invitation was issued.