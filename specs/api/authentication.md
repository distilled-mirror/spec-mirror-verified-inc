# Authentication

Requests to authenticated Verified API endpoints require an API key as an `Authorization` header value (_without_ a `Bearer` prefix).

**Example Request**

```bash
curl https://core-api.sandbox-verifiedinc.com/v2/1-click/verifications/channels \
  -H "Authorization: YOUR_API_KEY"
```

You can access and manage the API keys for your brands in the Verified [Dashboard](https://dashboard.verified.inc/).

> **Danger**
>
> **Never use Verified API keys client side. Only use them server side.** Verified API keys allow you to source sensitive data about users, so you must keep them secure. If you use a Verified API key client side, our firewall will block your request, and you'll get [this firewall error](https://docs.verified.inc/reference/api/errors.md#api-key-used-client-side).

Your company account can have one or more brands, and each brand can have one or more API keys. Each API key is specific to a brand and an [environment](https://docs.verified.inc/reference/api/environments.md).

> **Why Multiple Brands?**
>
> Your company account can have one or more brands. Generally, you'll only need one brand, but there are some cases where it's helpful to use multiple. For example:
>
>
> - **If you have multiple products:** If you have products that go by different names, it can be useful to create different brands to help users know which product they're using 1-Click Signup for — and to help your team track metrics specific to that product.
> - **If you want to try different brand settings:** If you want to change brand settings without affecting your existing implementation (even in Sandbox), you can duplicate your brand and configure different settings on the new brand.

---

Source: https://docs.verified.inc/reference/api/authentication
Section: Reference — https://docs.verified.inc/reference.md
Previous: API — https://docs.verified.inc/reference/api.md
Next: Environments — https://docs.verified.inc/reference/api/environments.md
