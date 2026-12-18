# Environments

We expose two environments: **Sandbox** and **Production**.

> **Use Sandbox for Development and Testing**
>
> **Please do all development work and testing against our [Sandbox](https://docs.verified.inc/reference/api/environments.md#sandbox) environment,** which returns mock data. You can use our [Production](https://docs.verified.inc/reference/api/environments.md#production) environment when you're ready to go live.

## Sandbox

|  |  |
| --- | --- |
| Domain | `sandbox-verifiedinc.com` |
| Base URL | `https://core-api.sandbox-verifiedinc.com/v2` |

> **Heads Up**
>
> The Sandbox domain is `sandbox-verifiedinc.com` but the Production domain is `verified.inc`.

### Mock Data

In Sandbox, we return mock user data regardless of what phone (or email) [identifier](https://docs.verified.inc/reference/data/inputs.md#identifiers) you use.

> **Use Your Own Phone Number**
>
> **We recommend that you use own phone number,** so you can succesfully receive SMS messages during testing. We return mock data for any phone number in Sandbox (other than those for specific [test users](https://docs.verified.inc/1-click-signup/test-users.md) designed to not return data).

> **Use Our Test Users**
>
> **We recommend that you use our [test users](https://docs.verified.inc/1-click-signup/test-users.md),** which cover a wide variety of different test cases.

If you'd like us to return custom mock data for your phone number(s), please email us at [Support@Verified.inc](mailto:Support@Verified.inc) — we're happy to enable that for you.

## Production

|  |  |
| --- | --- |
| Domain | `verified.inc` |
| Base URL | `https://core-api.verified.inc/v2` |

> **Heads Up**
>
> The Sandbox domain is `sandbox-verifiedinc.com` but the Production domain is `verified.inc`.

---

Source: https://docs.verified.inc/reference/api/environments
Section: Reference — https://docs.verified.inc/reference.md
Previous: Authentication — https://docs.verified.inc/reference/api/authentication.md
Next: Endpoints — https://docs.verified.inc/reference/api/endpoints.md
