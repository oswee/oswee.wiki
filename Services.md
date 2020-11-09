WIP draft ideas

### signup.api.oswee.com

Handles only Signup logic. Interacts with the Auth to check the existence of the user. Takes off some load of the Auth.

### signin.api.oswee.com

Handles all Sign In requests. Interacts with the Auth. Takes off some load of the Auth.

In general... Sign Up and Sign In can be merged into single massive Auth service. And probably every instance set can be targeted towards specific region. This would allow to utilize RAM for the caching [???].

### auth.api.oswee.com

One of central and heavily used **internal** services to handle the authentication and authorization.

### core.api.oswee.com

Returns the information about the applications and the modules.

### user.api.oswee.com

Handles all user related information. RBAC rules, profile data

### stakeholder.api.oswee.com

One of the central services as all data belongs to the specific stakeholder.

## Ideas
- account.user.api.oswee.com
- profile.user.api.oswee.com
- stakeholder.user.api.oswee.com

## Links

- https://cloud.google.com/apis/design/naming_convention#product_names