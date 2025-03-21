Each user should have exactly one user account, which may have associated multiple logins (credentials for authentication). The account must have a unique email address. An account may have at most one login for each authentication service/option available.

- Local login uses an email address (the same one associated with the account) and a password. Users may request a password reset using the link below the login box.

![image](https://github.com/user-attachments/assets/e7c06a78-163a-4259-b762-b6b4c8b28fbc)

- External logins use external authentication services (like [CAS](https://github.com/ReCodEx/cas-auth-ext) or OAuth). The button will open a new window where the credentials are verified.

![image](https://github.com/user-attachments/assets/e903fe28-530d-4665-9876-a9ec89836719)

ReCodEx uses JWT authentication tokens which are issued when the user is authenticated by one of the methods above. The token is stored both in cookies and local storage, so it is shared among the tabs/windows of your browser. However, multiple such tokens may exist for each user, so the user may stay logged in from multiple devices.

A token (i.e., the user session) has an expiration time (set to 7 days by default). If a user uses the application regularly, the token is transparently renewed.

The *logout* operation only removes the token from the current browser, thus explicitly terminating the session. Tokens (sessions) on other devices (in other browsers) remain unaffected. However, some security-sensitive operations (like changing local passwords) invalidate all existing tokens.

### Registration

- Local registration allows anyone with a valid email address to create an account. The address is verified in the process as the ReCodEx sends the verification token (link) via email. This option is considered vulnerable and disabled by default.
- External registration is embedded in the authentication process. A new account is created if the external authentication process is completed successfully.

A user who registered via external registration can also create a local login (user Settings page > Create local account button). This may be prudent in case your external authentication service is less reliable (so that the user has an alternative means to authenticate to the system).

![image](https://github.com/user-attachments/assets/bc8dc636-bd89-421c-9272-3701aa3e9ed9)

If the registration process fails, contact your course supervisor first. A supervisor can issue an invitation. If this option is not appropriate for some reason, contact the administrator of your ReCodEx instance.

### Other ways to get an account

For special cases, when a user cannot be authenticated externally and local registration is disabled, a teacher may send a user *an invitation* (Group Students page > Add Student > Invite to Register). This requires the teacher to fill in basic user data and a link with a one-time token is sent to the provided email address. The link leads to a page where the new user can fill in the new password for the local account. After creation, the invited user is also instantly added to the group (as a student) from which the invitation was issued.

A user account can also be created (and modified) manually by the super admin.

### Expiration (old accounts)

A user account or its logins do not expire in ReCodEx. However, ReCodEx supervisors may have policies for removing old accounts and ReCodEx provides CLI commands for this operation. If used, old accounts (that have not been used for some time) are first disabled. If they remain disabled for some time longer, they will be deleted. Recommended periods are 3 years before disabling, an additional 2 years (i.e., 5 years total) before deletion.

A supervisor may manually disable an account for other reasons (like malicious behavior of the user) or re-enable it (e.g. if a previously inactive user wants to attend more courses).

### API tokens (advanced users)

An authenticated user may create additional JWT tokens in the UI (at the user Settings page > Generate Application Token panel). This may be practical for applications that require access to the ReCodEx API via a script or when using [ReCodEx CLI](https://github.com/ReCodEx/cli).

![image](https://github.com/user-attachments/assets/2420d9d3-74e9-4842-bdd3-98ef5c29c127)

The tokens use different scopes (level of access) that further restrict allowed operations
- **Master** - full scope allowed by the user's role (the same level you are using in the web application)
- **Read-only** - full scope for all reading operations (useful for loading data from ReCodEx)
- **Plagiarism detection** - special scope used for 3rd party tools that perform similar detection on submitted solutions (allowed downloading the solutions and uploading similarity results)
- **Reference solutions** - access to exercises (read-only) and reference solutions (RW) for external assessment of the exercises' quality (e.g., whether an exercise can be solved by LLM).

The default expiration time is 7 days. This is also the maximum for the Master scope (other scopes may allow longer periods).

If the *Allow refreshing* option is enabled, the token can request refreshing (a new token with the same scope and user identification is generated).