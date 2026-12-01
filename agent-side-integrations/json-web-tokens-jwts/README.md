---
description: >-
  Learn how to generate JSON Web Tokens (JWTs) for automatic authentication when
  using the Agent JS API and/or IFrame embeds.
---

# Authentication (JWTs)

### Overview

JSON Web Tokens (JWTs) can be used for automatic authentication when using the [Agent JS API](../agent-sdk/) and/or [IFrame embeds](../custom-iframe-embeds.md). For example, adding a JSON Web Token (JWT) as a query parameter allows the IFrame embed to load with the specified user already logged in.&#x20;

{% hint style="success" %}
There's no need to create the specified user ahead of time - this is all done automatically through use of JWTs.
{% endhint %}

### Generate the JWT

The JWT is a token that carries information about which account it is, and who the specified user is. It is cryptographically signed by a RS256 private key on your backend. You will share with us the associated public key in your [account settings](https://cobrowse.io/dashboard/settings/integrations) so that we can verify the request is from you and auto-authenticate the specified user to your account.&#x20;

{% hint style="info" %}
Want to know more about JWTs? See [https://jwt.io/](https://jwt.io/) for the standard, open source libraries in many languages and more!
{% endhint %}

The JWT you create and sign should contain the following claims:

<table data-header-hidden><thead><tr><th width="150">Claim</th><th>Description</th></tr></thead><tbody><tr><td>Claim</td><td>Description</td></tr><tr><td><strong>iat</strong><br>required</td><td>Issued at time - this should be the time you created the JWT.</td></tr><tr><td><strong>exp</strong><br>required</td><td>Expiry time - after this time we won't accept this JWT any more. How long JWTs you create last for is up to you, but we would recommend expiring them no more than a day after creation for security purposes.</td></tr><tr><td><strong>aud</strong><br>required</td><td>Audience - must always be <code>https://cobrowse.io</code>.</td></tr><tr><td><strong>iss</strong><br>required</td><td>Issuer - Should be the license key for your Cobrowse account which can be found at <a href="https://cobrowse.io/dashboard/settings">account settings</a>.</td></tr><tr><td><strong>sub</strong><br>required</td><td>Subject - The email of the support agent that you'd like to auto-authenticate. User will be automatically created if it does not yet exist. On self-hosted instances the subject must also match <a href="../../enterprise-self-hosting/getting-started/restricting-who-can-sign-in.md"><code>allowed_usernames</code></a> if that is configured.</td></tr><tr><td><strong>displayName</strong><br>optional</td><td>Agent Display Name - The name of the support agent (may be displayed to the end user).</td></tr><tr><td><strong>role</strong><br>optional</td><td>User role - 'administrator' or 'agent'. Used for admin-level API calls, e.g. <a href="../agent-sdk/sample-code-snippets.md#check-the-number-of-active-sessions">listing active sessions</a>.</td></tr><tr><td><strong>policy</strong><br>optional</td><td>Policy - Optionally limit the scope of the JWT (e.g. limiting which devices can be listed and connected to). See the <a href="jwt-policies.md">docs on policies</a> for more details.</td></tr></tbody></table>

{% hint style="warning" %}
Your **sub** and **displayName** claims are used for audit trail purposes. Along with the policy claim, they also scope agent access to your end-user's devices/information. This means that setting these claims as shared values between users is not recommended.
{% endhint %}

Follow these steps to generate your JWT:

1. Generate an RS256 key pair by clicking the "Generate" button in the [integration settings page](https://cobrowse.io/dashboard/settings/integrations).
2. Keep the private key safe, and do not change the public key in the JWT SSO text box.&#x20;
3. Sign your claims object using your private key downloaded from step 1. Find a range of JWT signing libraries at [https://jwt.io/](https://jwt.io/). (Video guide below.)
4. Add the JWT as a query parameter to the [IFrame source URL](../custom-iframe-embeds.md), or pass it to the [Agent JS API](../agent-sdk/).

### Generate a JWT from the command line

To try out JWT authentication before writing your own signing code, you can generate a JWT with our [`cobrowse-enterprise`](https://www.npmjs.com/package/cobrowse-enterprise) command line tool. You'll need [Node.js](https://nodejs.org/) installed.

```sh
npx cobrowse-enterprise@latest jwt \
  --issuer your_cobrowse_license_key \
  --subject joe@example.com \
  --display-name 'Joe Example' \
  --role agent \
  --private-key-file your-private-key.pem \
  --expires 60
```

The tool prints a signed JWT containing the claims described above. `--issuer` and `--subject` are required. `--expires` is the number of minutes until the JWT expires, and defaults to 60. To limit the scope of the JWT, pass a [policy](./jwt-policies.md) as JSON with `--policy`, or from a file with `--policy-file`.


### Step-by-step guidance

We recorded a video showing the complete steps to generate a RS256 private key, use it to sign a JSON object with the required claims, and use it as a query parameter to automatically authenticate the specified user. &#x20;

{% embed url="https://player.vimeo.com/video/812858694?amp;app_id=58479&amp;autopause=0&amp;player_id=0&badge=0" %}
Generate a JWT Token
{% endembed %}

We also recorded a video showing how to use the JWT Policy claim to restrict the scope of the JWT to a filtered set of devices. [https://www.youtube.com/watch?v=LCNEtzMv5U0](https://www.youtube.com/watch?v=LCNEtzMv5U0)



