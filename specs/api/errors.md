# Errors

## Firewall Errors

You will get a network error if your API request is blocked by our firewall.

### Generic

|  |  |
| --- | --- |
| HTTP Status Code | `403` |

**Firewall Error: 418 (Generic)**

```typescript
{
    "error": "Request blocked by firewall",
    "message": "Your request was blocked by our firewall. Please contact us if you believe this was in error."
}
```

### API Key Used Client Side

|  |  |
| --- | --- |
| HTTP Status Code | `418` |

**Firewall Error: API Key Used Client Side**

```typescript
{
    "error": "Request blocked by firewall",
    "message": "Your request was blocked by our firewall because your API key is being used client side. Verified API keys must only be used server side. Please contact us if you believe this was in error."
}
```

> **Danger**
>
> **Never use Verified API keys client side. Only use them server side.** Verified API keys allow you to source sensitive data about users, so you must keep them secure. If you use a Verified API key client side, our firewall will block your request, and you'll get [this firewall error](https://docs.verified.inc/reference/api/errors.md#api-key-used-client-side).

### Rate Limit

|  |  |
| --- | --- |
| HTTP Status Code | `429` |

**Firewall Error: 429 (Rate Limit)**

```typescript
{
    "error": "Request blocked by firewall",
    "message": "Your request was blocked by our firewall due to abnormally high request volume. Please contact us if you believe this was in error."
}
```

## Application Errors

### 1-Click Signup

To handle application level errors (returned by Verified API endpoints) for 1-Click Signup, we recommend that you primarily use the response body's `data.errorCode`, which is a Verified specific error code. See Verified Error Codes below for descriptions of what each code means.

#### `Error` Type

_This definition is also in [`Error`](https://docs.verified.inc/reference/api/types.md#error) in [Types](https://docs.verified.inc/reference/api/types.md)._

**Error Type**

```typescript
{
    name: string,
    message: string,
    code: number,
    className: string,
    data: {
        errorCode?: string,
        additionalInputs?: string[], // only for error code OCE011
        inputAttemptsExceeded?: string[], // only for error code OCE019
        identifiers?: {
            [identifierKey: string]: string
        },
        verificationMethod?: {
            [identifierKey: string]: string
        },
        riskSignals?: RiskSignals // only for error codes OCE011, OCE012, OCE013, OCE017, and OCE019
        attemptsRemaining?: integer, // only for OCV error codes
        expiresAt?: integer // only for OCV error codes
    }
}
```

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `name` | `string` | `PascalCase` | Name of the error | `"BadRequest"` |
| `message` | `string` | `Sentence case` | Message for developer that explains the error | `"Additional information is required to source data for user: birthDate"` |
| `code` | `number` | 3 digits (0-9) | [HTTP response status code](https://httpwg.org/specs/rfc9110.html#overview.of.status.codes) | `400` |
| `className` | `string` | `kebab-case` | Class of error | `bad-request` |
| `data.errorCode` | **`enum`** See [Error Codes](https://docs.verified.inc/reference/api/errors.md#verified-error-codes) for possible values | 3 letters and 3 digits (0-9) | [Verified error code](https://docs.verified.inc/reference/api/errors.md#verified-error-codes) | `"OCE011"` |
| `data.additionalInputs` | `string[]` | `camelCase` | Additional inputs to source [credentials](https://docs.verified.inc/reference/data/outputs.md#credentials) for user, where multiple values indicates **inclusive OR** (only included for [`OCE011`](https://docs.verified.inc/reference/api/errors.md#oce011)) | `["birthDate", "ssn4"]` |
| `data.inputAttemptsExceeded` | `string[]` | `camelCase` | Input(s) for which the attempts limit (3 for each input) has been exceeded (only included for [`OCE019`](https://docs.verified.inc/reference/api/errors.md#oce019)) | `["birthDate", "ssn4"]` |
| `data.identifiers` | `object` | `camelCase` | [Identifiers](https://docs.verified.inc/reference/data/inputs.md#identifiers) includede in the request | `["birthDate", "ssn4"]` |
| `data.verificationMethod` | `object` | `camelCase` | [Verification method](https://docs.verified.inc/reference/data/outputs.md#verification-method) for [identifiers](https://docs.verified.inc/reference/data/inputs.md#identifiers) includede in the request | `["birthDate", "ssn4"]` |
| `identifierKey` | **`enum`** Possible values (see [identifiers](https://docs.verified.inc/reference/data/inputs.md#identifiers) for details): - `phone` - `email` | `camelCase` | The type of identifier | `"phone"` |
| `data.riskSignals` | [`RiskSignals`](https://docs.verified.inc/reference/api/types.md#risksignals) | `object` | [Verified risk signals](https://docs.verified.inc/reference/data/outputs.md#risk-signals) associated with the 1-Click Signup event (only included for [`OCE011`](https://docs.verified.inc/reference/api/errors.md#oce011), [`OCE012`](https://docs.verified.inc/reference/api/errors.md#oce012), [`OCE013`](https://docs.verified.inc/reference/api/errors.md#oce013), [`OCE017`](https://docs.verified.inc/reference/api/errors.md#oce017), and [`OCE019`](https://docs.verified.inc/reference/api/errors.md#oce019)) | See [`RiskSignals` example](https://docs.verified.inc/reference/api/types.md#example-risksignals) |
| `data.atteptsRemaining` | `integer` | Any number of digits (0-9) | How many verification attempts the user has remaining | `3` |
| `data.expiresAt` | `integer` | [Unix time](https://en.wikipedia.org/wiki/Unix_time) (milliseconds) | When the verification expires (meaning it can no longer succeed) | `1760053995000` |

##### Example

**Error Example**

```typescript
{
    "name": "BadRequest",
    "message": "Additional information is required to source data for user: birthDate, ssn4"
    "code": 400,
    "className": "bad-request",
    "data": {
        "errorCode": "OCE011",
        "additionalInputs": ["birthDate", "ssn4"], // inclusive OR: can pass either or both in next call
        "identifiers": {
            "phone": "+12125550010",
            "email": "richard@piedpiper.com"
        },
        "verificationMethod": {
            "phone": "otp",
            "email": "otp"
        },
        "riskSignals": {
            "overall": {
                "score": 0, // always enabled
                "level": "low", // always enabled
                "recommendation": "allow", // always enabled
                "reasonCodes": [ // add on (ask Verified support to enable)
                    "OCR10021"
                ]
            },
            "phone": { // add on (ask Verified support to enable)
                "carrier": {
                    "id": 0,
                    "name": "Example Carrier"
                }
                "reasonCodes": [
                    "OCR20004",
                    "OCR20005",
                    "OCR20007",
                    "OCR20101"
                ]
            },
            "email": { // add on (ask Verified support to enable)
                "reasonCodes": [
                    "OCR60001",
                    "OCR60002"
                ]
            }
        }
    }
}
```

---

#### Verified Error Codes

An `errorCode` is a Verified specific error code consisting of 3 letters and 3 numbers:

- Codes that begin with `ERR` are generic.
- Codes that begin with `SKE` are specific to the [`/client/1-click` path](https://docs.verified.inc/reference/api/endpoints.md#post-client1-click), which creates a session key for use in the Verified client [SDK](https://docs.verified.inc/1-click-signup/guides/sdk-integration.md). (`SKE` refers to a Session Key Error.)
- Codes that begin with `OCE` are specific to 1-Click Signup: the `/1-click` path. (`OCE` refers to a One Click Error.)

##### Most Common Errors

###### `SKE001`

|  |  |
| --- | --- |
| `message` | `"Brand cannot be used for SDK. Its integration type must be 'SDK'."` |

> **Note**
>
> This error is only returned if you're using the **SDK** integration type.

> **When This Is Returned**
>
> When `POST /client/1-click` is called for a brand not approved for the **SDK** integration type.

> **How to Handle**
>
> Get approval for the **SDK** integration type, and then try the request again.

---

###### `SKE002`

|  |  |
| --- | --- |
| `message` | `"Error resolving data"` |
| `data.phone` | "phone" is required |

> **Note**
>
> This error is only returned if you're using the **SDK** integration type.

> **When This Is Returned**
>
> When an API key used to call POST /client/1-click (to create a session key for initializing the SDK) is for a brand whose **phoneVerificationType** is**byCustomer**, the phone number must be included in the request body.

> **How to Handle**
>
> Include a phone number in the request body.

---

###### `OCE011`

|  |  |
| --- | --- |
| `message` | `"Additional information is required to source data for user: {inputs}"` |
| `data.additionalInputs` | `[inputs]` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `{ [identifierType: string]: string }` |
| `data.riskSignals` | [`RiskSignals`](https://docs.verified.inc/reference/api/types.md#risksignals) |

> **When This Is Returned**
>
> When additional information is required to source verified user data through 1-Click Signup.

> **How to Handle**
>
> Prompt the user to input the additional information, and then call the Verified API again.

> **Inclusive OR**
>
> The `inputs` included in `message` and `data.additionalInputs` is a comma separated list of additional information.
>
>
> **Multiple values always indicate an inclusive OR:** that is, you can **pass one or more** of the additional inputs. You do _not_ need to pass all of the additional inputs included in the list!
>
>
> For example, if `inputs` is `birthDate, ssn4`, you can pass either the user's birth date or their SSN4 (or both). We always recommend passing just one first because both are required only very rarely and, if they _are_ both required, you will get another `OCE011` error code indicating that the other one is required.

Currently `inputs` will always include one of more of birth date, SSN4, and first name — see the examples below.

> **Tip**
>
> **We recommend using birth date over SSN4 when possible because:**
>
>
> 1. Users are typically more comfortable providing their birthday.
> 2. Some users will have an autofill option for birthday from their browser or OS.
> 3. Everyone has a birthday, but not everyone has an SSN.

**Example: Birth Date Only**

```typescript
{
    ...
    "message": "Additional information is required to source data for user: birthDate"
    ...
    "data": {
        "errorCode": "OCE011",
        "additionalInputs": ["birthDate"],
        ...
    }
}
```

**Example: Birth Date and First Name**

```typescript
{
    ...
    "message": "Additional information is required to source data for user: birthDate, fullName.firstName"
    ...
    "data": {
        "errorCode": "OCE011",
        "additionalInputs": ["birthDate", "fullName.firstName"], // inclusive OR: can pass one or more in next call
        ...
    }
}
```

**Example: Birth Date, First Name and SSN4**

```typescript
{
    ...
    "message": "Additional information is required to source data for user: birthDate, fullName.firstName, ssn4"
    ...
    "data": {
        "errorCode": "OCE011",
        "additionalInputs": ["birthDate", "fullName.firstName", "ssn4"], // inclusive OR: can pass one or more in next call
        ...
    }
}
```

---

###### `OCE012`

|  |  |
| --- | --- |
| `message` | `"BirthDate mismatch." \| "SSN4 mismatch." \| "FirstName mismatch." \| "BirthDate mismatch and SSN4 mismatch." \| "BirthDate mismatch and FirstName mismatch." \| "SSN4 mismatch and FirstName mismatch." \| "BirthDate mismatch and SSN4 mismatch and FirstName mismatch."` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `{ [identifierType: string]: string }` |
| `data.riskSignals` | [`RiskSignals`](https://docs.verified.inc/reference/api/types.md#risksignals) |

> **When This Is Returned**
>
> When the inputted birth date or SSN4 (or both) does not match Verified records.

> **How to Handle**
>
> Prompt the user to try again or confirm that the value they provided is accurate. If they confirm, fall back to a manual signup flow.

> **Sandbox Validation**
>
> **In [Sandbox](https://docs.verified.inc/reference/api/environments.md#sandbox), you need to do the following to pass validation:**
>
>
> - If you use `birthDate`, use a value of `"1989-08-01"`.
> - If you use `ssn4`, use a value of `"6789"`.
>
>
> If you use other values, you'll get the [`OCE012`](https://docs.verified.inc/reference/api/errors.md#oce012) error code, which indicates that there's a mismatch.

**Example: Birth Date Only**

```typescript
{
    ...
    "message": "BirthDate mismatch."
    ...
    "data": {
        "errorCode": "OCE012",
        ...
    }
}
```

**Example: Birth Date and First Name**

```typescript
{
    ...
    "message": "BirthDate mismatch and FirstName mismatch."
    ...
    "data": {
        "errorCode": "OCE012",
        ...
    }
}
```

---

###### `OCE013`

|  |  |
| --- | --- |
| `message` | `"No credentials found"` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `true` |
| `data.riskSignals` | [`RiskSignals`](https://docs.verified.inc/reference/api/types.md#risksignals) |

> **When This Is Returned**
>
> When Verified is unable to source data for a user.

> **How to Handle**
>
> Fall back to a manual signup flow.

See [Risk Signals](https://docs.verified.inc/reference/data/outputs.md#risk-signals) and [Verification Method](https://docs.verified.inc/reference/data/outputs.md#metadata) metadata for more information.

---

###### `OCE017`

|  |  |
| --- | --- |
| `message` | `"1-Click Blocked: Risk Score Too High"` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `true` |
| `data.riskSignals` | [`RiskSignals`](https://docs.verified.inc/reference/api/types.md#risksignals) |

> **When This Is Returned**
>
> When Verified blocks returning data for a user because the risk score is too high (over 600).

> **How to Handle**
>
> Reject the user or flag them and fall back to a manual signup flow.

See [Risk Signals](https://docs.verified.inc/reference/data/outputs.md#risk-signals) and [Verification Method](https://docs.verified.inc/reference/data/outputs.md#metadata) metadata for more information.

---

###### `OCE019`

|  |  |
| --- | --- |
| `message` | `"Maximum input attempts exceeded. Please try again later."` |
| `data.inputAttemptsExceeded` | `[inputs]` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `{ [identifierType: string]: string }` |
| `data.riskSignals` | [`RiskSignals`](https://docs.verified.inc/reference/api/types.md#risksignals) |

> **When This Is Returned**
>
> When the maximum number of birth date attempts has been exceeded.

> **How to Handle**
>
> Consider flagging or restricting the phone number associated with the user, so a bad actor cannot keep trying new birth date values.

The `inputs` included in `data.inputAttemptsExceeded` is a comma separated list of inputs for which the attempts limit has been exceeded.

Currently `inputs` will always include one of more of birth date, SSN4, and first name — see the examples below. **The attempts limit for either type of input is 3 unique values within 30 minutes.**

**Example: Birth Date Only**

```typescript
{
    ...
    "message": "Maximum input attempts exceeded. Please try again later."
    ...
    "data": {
        "errorCode": "OCE019",
        "inputAttemptsExceeded": ["birthDate"],
        ...
    }
}
```

**Example: SSN4 Only**

```typescript
{
    ...
    "message": "Maximum input attempts exceeded. Please try again later."
    ...
    "data": {
        "errorCode": "OCE019",
        "inputAttemptsExceeded": ["ssn4"],
        ...
    }
}
```

**Example: Both Birth Date and SSN4**

```typescript
{
    ...
    "message": "Maximum input attempts exceeded. Please try again later."
    ...
    "data": {
        "errorCode": "OCE019",
        "inputAttemptsExceeded": ["birthDate", "ssn4"],
        ...
    }
}
```

---

###### `OCE020`

|  |  |
| --- | --- |
| `message` | `"Brand cannot be used for 1-Click API"` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `{ [identifierType: string]: string }` |

> **When This Is Returned**
>
> When `POST /1-click` is called for a brand not approved for the **API** integration type.

> **How to Handle**
>
> Get approval for the **API** integration type, and then try the request again.

---

###### `OCE021`

|  |  |
| --- | --- |
| `message` | `"User Opted Out"` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `{ [identifierType: string]: string }` |

> **When This Is Returned**
>
> When the user has opted out of the 1-Click Signup flow in the SDK.

> **How to Handle**
>
> Request **GET /1-click/:identityUuid** endpoint using **identityUuid** to retrieve the metadata. Learn how to use the metadata [here](https://docs.verified.inc/reference/api/types.md#1clickentity).

See [Verification Method](https://docs.verified.inc/reference/data/outputs.md#metadata) metadata for more information.

##### All Errors

###### `ERR001`

|  |  |
| --- | --- |
| `message` | `"1-Click error code"` |

> **When This Is Returned**
>
> When there is a general, uncategorized 1-Click Signup error.

> **How to Handle**
>
> Start 1-Click Signup over again, or fall back to a manual signup flow.

---

###### `OCE001`

|  |  |
| --- | --- |
| `message` | `"1-Click error code"` |

> **How to Handle**
>
> Start 1-Click Signup over again, or fall back to a manual signup flow.

---

###### `OCE002`

|  |  |
| --- | --- |
| `message` | `"Unsupported phone number to use 1-Click"` |

> **When This Is Returned**
>
> When the phone number is unsupported or has an invalid format.

> **How to Handle**
>
> Prompt user to reenter phone number.

> **You Should Never Get This Error**
>
> You should validate phone numbers client side, so you only call the Verified API with supported phone numbers.

[Phone identifiers](https://docs.verified.inc/reference/data/inputs.md#identifiers) (which are passed as inputs to the Verified API) must be in [E.164](https://www.twilio.com/docs/glossary/what-e164) format: for example, `"+12125550010"`. 1-Click Signup currently only supports US phone numbers (ones that start with country code `+1`).

---

###### `OCE003`

|  |  |
| --- | --- |
| `message` | `"Either 'phone' or 'email' is required"` |

> **When This Is Returned**
>
> When you don't include a phone or email when calling POST /1-click.

> **How to Handle**
>
> Prompt user to enter a phone number and/or email address, and then call POST /1-click with that phone and/or email.

> **You Should Never Get This Error**
>
> You should always pass a phone number, email address, or both to the Verified API because 1-Click Signup does not work without them.

---

###### `OCE004`

|  |  |
| --- | --- |
| `message` | `"User not found"` |

> **When This Is Returned**
>
> When Verified cannot find a user.

> **How to Handle**
>
> Fall back to a manual signup flow.

> **You Should Never Get This Error**
>
> Verified should always either be able to return data for a user or return another error code, like OCE013.

---

###### `OCE005`

|  |  |
| --- | --- |
| `message` | `"User Credentials or Credential Requests are missing"` |

> **When This Is Returned**
>
> When Verified cannot find credentials or credential requests for the 1-Click flow.

> **How to Handle**
>
> Fall back to a manual signup flow.

> **You Should Never Get This Error**
>
> Verified should always be able to use default credential requests and return credentials for a user or return another error code, like OCE013.

---

###### `OCE006`

|  |  |
| --- | --- |
| `message` | `"User identifier is missing"` |

> **When This Is Returned**
>
> When you don't include a phone or email identifier when calling POST /1-click.

> **How to Handle**
>
> Prompt user to enter one or more identifiers (phone number and/or email address), and then call POST /1-click with those identifiers.

> **You Should Never Get This Error**
>
> You should always pass at least one identifier to the Verified API for 1-Click Signup to work.

---

###### `OCE007`

|  |  |
| --- | --- |
| `message` | `"Unable to use 1-click due to missing mandatory credentials"` |

> **When This Is Returned**
>
> When Verified cannot source data for a mandatory credential.

> **How to Handle**
>
> Fall back to a manual signup flow. Consider setting the credential in question to be non-mandatory.

You'll only get this error if you set `mandatory` to `yes` in the [credential request](https://docs.verified.inc/reference/api/types.md#credentialrequest) for a [credential](https://docs.verified.inc/reference/data/outputs.md#credentials). (Generally, you'd do this for the default credential requests defined for your brand in the [Dashboard](https://dashboard.verified.inc/), though you can also set it at the code level per API request.) We don't recommend doing this because it will prevent any credential data from being returned. In other words, if we can't source data for a mandatory credential, we won't return data for _any_ credentials.

Instead, for `mandatory` we recommend using `if_available` or `no`. Then, if we can't source data for that credential, we'll still return data for other credentials. There's only a difference between those two options if you're using the **SDK** integration type, in which case `if_available` still marks the credential field as required, whereas `no` marks it as optional.

---

###### `OCE008`

|  |  |
| --- | --- |
| `message` | `"Invalid or expired verification code"` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `{ [identifierType: string]: string }` |

> **Note**
>
> This error is only returned if you're using the **Semi-Hosted (in v2.0)** integration type.

> **When This Is Returned**
>
> When the user input does not match the verification code, or when the user input matches an expired verification code.

> **How to Handle**
>
> Call the Verified API again to create a new verification code, send this code to the user via SMS, and prompt the user to input the new code.

Verification codes expire after 5 minutes.

---

###### `OCE009`

|  |  |
| --- | --- |
| `message` | `"Verification code is required"` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `{ [identifierType: string]: string }` |

> **Note**
>
> This error is only returned if you're using the **Semi-Hosted (in v2.0)** integration type.

> **When This Is Returned**
>
> When you don't include a user input for verification code calling GET /1-click.

> **How to Handle**
>
> Prompt the user to input the verification code you sent them via SMS, and then call GET /1-click with that user input.

> **You Should Never Get This Error**
>
> If you're using the Semi-Hosted integration type, you should always call GET /1-click with a user input for verification code.

---

###### `OCE010`

|  |  |
| --- | --- |
| `message` | `"Missing required fields to autofill credentials"` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `{ [identifierType: string]: string }` |

> **When This Is Returned**
>
> When Verified cannot source data for a mandatory credential.

> **How to Handle**
>
> Fall back to a manual signup flow. Consider setting the credential in question to be non-mandatory.

> **You Should Never Get This Error**
>
> Verified should always either be able to return data for a user or return another error code, like OCE013 or OCE007.

---

###### `OCE011`

|  |  |
| --- | --- |
| `message` | `"Additional information is required to source data for user: {inputs}"` |
| `data.additionalInputs` | `[inputs]` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `{ [identifierType: string]: string }` |
| `data.riskSignals` | [`RiskSignals`](https://docs.verified.inc/reference/api/types.md#risksignals) |

> **When This Is Returned**
>
> When additional information is required to source verified user data through 1-Click Signup.

> **How to Handle**
>
> Prompt the user to input the additional information, and then call the Verified API again.

> **Inclusive OR**
>
> The `inputs` included in `message` and `data.additionalInputs` is a comma separated list of additional information.
>
>
> **Multiple values always indicate an inclusive OR:** that is, you can **pass one or more** of the additional inputs. You do _not_ need to pass all of the additional inputs included in the list!
>
>
> For example, if `inputs` is `birthDate, ssn4`, you can pass either the user's birth date or their SSN4 (or both). We always recommend passing just one first because both are required only very rarely and, if they _are_ both required, you will get another `OCE011` error code indicating that the other one is required.

Currently `inputs` will always include one of more of birth date, SSN4, and first name — see the examples below.

> **Tip**
>
> **We recommend using birth date over SSN4 when possible because:**
>
>
> 1. Users are typically more comfortable providing their birthday.
> 2. Some users will have an autofill option for birthday from their browser or OS.
> 3. Everyone has a birthday, but not everyone has an SSN.

**Example: Birth Date Only**

```typescript
{
    ...
    "message": "Additional information is required to source data for user: birthDate"
    ...
    "data": {
        "errorCode": "OCE011",
        "additionalInputs": ["birthDate"],
        ...
    }
}
```

**Example: Birth Date and First Name**

```typescript
{
    ...
    "message": "Additional information is required to source data for user: birthDate, fullName.firstName"
    ...
    "data": {
        "errorCode": "OCE011",
        "additionalInputs": ["birthDate", "fullName.firstName"], // inclusive OR: can pass one or more in next call
        ...
    }
}
```

**Example: Birth Date, First Name and SSN4**

```typescript
{
    ...
    "message": "Additional information is required to source data for user: birthDate, fullName.firstName, ssn4"
    ...
    "data": {
        "errorCode": "OCE011",
        "additionalInputs": ["birthDate", "fullName.firstName", "ssn4"], // inclusive OR: can pass one or more in next call
        ...
    }
}
```

---

###### `OCE012`

|  |  |
| --- | --- |
| `message` | `"BirthDate mismatch." \| "SSN4 mismatch." \| "FirstName mismatch." \| "BirthDate mismatch and SSN4 mismatch." \| "BirthDate mismatch and FirstName mismatch." \| "SSN4 mismatch and FirstName mismatch." \| "BirthDate mismatch and SSN4 mismatch and FirstName mismatch."` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `{ [identifierType: string]: string }` |
| `data.riskSignals` | [`RiskSignals`](https://docs.verified.inc/reference/api/types.md#risksignals) |

> **When This Is Returned**
>
> When the inputted birth date or SSN4 (or both) does not match Verified records.

> **How to Handle**
>
> Prompt the user to try again or confirm that the value they provided is accurate. If they confirm, fall back to a manual signup flow.

> **Sandbox Validation**
>
> **In [Sandbox](https://docs.verified.inc/reference/api/environments.md#sandbox), you need to do the following to pass validation:**
>
>
> - If you use `birthDate`, use a value of `"1989-08-01"`.
> - If you use `ssn4`, use a value of `"6789"`.
>
>
> If you use other values, you'll get the [`OCE012`](https://docs.verified.inc/reference/api/errors.md#oce012) error code, which indicates that there's a mismatch.

**Example: Birth Date Only**

```typescript
{
    ...
    "message": "BirthDate mismatch."
    ...
    "data": {
        "errorCode": "OCE012",
        ...
    }
}
```

**Example: Birth Date and First Name**

```typescript
{
    ...
    "message": "BirthDate mismatch and FirstName mismatch."
    ...
    "data": {
        "errorCode": "OCE012",
        ...
    }
}
```

---

###### `OCE013`

|  |  |
| --- | --- |
| `message` | `"No credentials found"` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `true` |
| `data.riskSignals` | [`RiskSignals`](https://docs.verified.inc/reference/api/types.md#risksignals) |

> **When This Is Returned**
>
> When Verified is unable to source data for a user.

> **How to Handle**
>
> Fall back to a manual signup flow.

See [Risk Signals](https://docs.verified.inc/reference/data/outputs.md#risk-signals) and [Verification Method](https://docs.verified.inc/reference/data/outputs.md#metadata) metadata for more information.

---

###### `OCE014`

|  |  |
| --- | --- |
| `message` | `"1-Click Request Expired"` |

> **When This Is Returned**
>
> When a 1-Click Signup request is expired.

> **How to Handle**
>
> Start 1-Click Signup over again.

> **You Should Never Get This Error**
>
> Verified should always return error code OCE015 instead because the 1ClickEntity is deleted when it expires.

1-Click requests expire in 60 minutes.

---

###### `OCE015`

|  |  |
| --- | --- |
| `message` | `"1-Click Not Found"` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `{ [identifierType: string]: string }` |

> **When This Is Returned**
>
> When a 1-Click Signup request does not exist, for example when it has been deleted.

> **How to Handle**
>
> Start 1-Click Signup over again.

1-Click requests expire in 60 minutes.

---

###### `OCE016`

> 1-Click Conflict Request for Phone Number

|  |  |
| --- | --- |
| `message` | `"1-Click Conflict Request for this Phone Number, Please Try Again"` |

This error indicates a conflict due to the phone number being used in multiple 1-Click Signup requests simultaneously.

---

###### `OCE017`

|  |  |
| --- | --- |
| `message` | `"1-Click Blocked: Risk Score Too High"` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `true` |
| `data.riskSignals` | [`RiskSignals`](https://docs.verified.inc/reference/api/types.md#risksignals) |

> **When This Is Returned**
>
> When Verified blocks returning data for a user because the risk score is too high (over 600).

> **How to Handle**
>
> Reject the user or flag them and fall back to a manual signup flow.

See [Risk Signals](https://docs.verified.inc/reference/data/outputs.md#risk-signals) and [Verification Method](https://docs.verified.inc/reference/data/outputs.md#metadata) metadata for more information.

---

###### `OCE018`

|  |  |
| --- | --- |
| `message` | `"Maximum code attempts exceeded. Please start a new 1-Click flow."` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `{ [identifierType: string]: string }` |

> **Note**
>
> This error is only returned if you're using the **Semi-Hosted (in v2.0)** integration type.

> **When This Is Returned**
>
> When the maximum number of verification code attempts has been exceeded.

> **How to Handle**
>
> Start 1-Click Signup over again. Consider flagging or restricting the phone number associated with the user.

The maximum number of verification code attempts is 3.

---

###### `OCE019`

|  |  |
| --- | --- |
| `message` | `"Maximum input attempts exceeded. Please try again later."` |
| `data.inputAttemptsExceeded` | `[inputs]` |
| `data.identifiers` | `{ [identifierType: string]: string }` |
| `data.verificationMethod` | `{ [identifierType: string]: string }` |
| `data.riskSignals` | [`RiskSignals`](https://docs.verified.inc/reference/api/types.md#risksignals) |

> **When This Is Returned**
>
> When the maximum number of birth date attempts has been exceeded.

> **How to Handle**
>
> Consider flagging or restricting the phone number associated with the user, so a bad actor cannot keep trying new birth date values.

The `inputs` included in `data.inputAttemptsExceeded` is a comma separated list of inputs for which the attempts limit has been exceeded.

Currently `inputs` will always include one of more of birth date, SSN4, and first name — see the examples below. **The attempts limit for either type of input is 3 unique values within 30 minutes.**

**Example: Birth Date Only**

```typescript
{
    ...
    "message": "Maximum input attempts exceeded. Please try again later."
    ...
    "data": {
        "errorCode": "OCE019",
        "inputAttemptsExceeded": ["birthDate"],
        ...
    }
}
```

**Example: SSN4 Only**

```typescript
{
    ...
    "message": "Maximum input attempts exceeded. Please try again later."
    ...
    "data": {
        "errorCode": "OCE019",
        "inputAttemptsExceeded": ["ssn4"],
        ...
    }
}
```

**Example: Both Birth Date and SSN4**

```typescript
{
    ...
    "message": "Maximum input attempts exceeded. Please try again later."
    ...
    "data": {
        "errorCode": "OCE019",
        "inputAttemptsExceeded": ["birthDate", "ssn4"],
        ...
    }
}
```

### 1-Click Health

1-Click Health errors are returned via `errors` in a [`1ClickHealthEntity`](https://docs.verified.inc/reference/api/types.md#1clickhealthentity).

### 1-Click Verify

#### Limits

| Name | Value | Description |
| --- | --- | --- |
| Verification Message Expiration | 5 minutes | Time before a verification message (for example containing a verification code) expires |
| Verification Deletion | 24 hours | Time before a [`1ClickVerificationEntity`](https://docs.verified.inc/reference/api/types.md#1clickverificationentity) is deleted |
| Maximum Verification Attempts | 3 | Maximum number of times a user can attempt to verify, for a given verification flow |
| Maximum Verification Message Deliveries | 3 | Maximum number of times a verification message can be delivered, for a given verification flow |

#### Verified Error Codes

An `errorCode` is a Verified specific error code consisting of 3 letters and 3 numbers:

- Codes that begin with `ERR` are generic.
- Codes that begin with `OCV` are specific to 1-Click Verify: the `/1-click/verifications` path. (`OCV` refers to One Click Verify.)

###### `OCV001`

|  |  |
| --- | --- |
| `message` | `"Invalid or expired verification code"` |
| `data.attemptsRemaining` | `integer` |
| `data.expiresAt` | `integer` |

> **When This Is Returned**
>
> When the user submitted verification code is invalid or expired.

> **How to Handle**
>
> If there are attempts remaining, resend the verification message. Otherwise, start a new verification flow.

---

###### `OCV002`

|  |  |
| --- | --- |
| `message` | `"Maximum verification attempts exceeded"` |
| `data.attemptsRemaining` | `0` |
| `data.expiresAt` | `integer` |

> **When This Is Returned**
>
> When the user submitted verification code has been tried too many times.

> **How to Handle**
>
> Start a new verification flow.

---

###### `OCV003`

|  |  |
| --- | --- |
| `message` | `"Cannot resend code for this verification"` |
| `data.attemptsRemaining` | `integer` |
| `data.expiresAt` | `integer` |

> **When This Is Returned**
>
> When the verification message cannot be delivered again because the verification status is verified, expired, or failed.

> **How to Handle**
>
> Start a new verification flow.

---

###### `OCV004`

|  |  |
| --- | --- |
| `message` | `"Maximum send attempts exceeded"` |
| `data.attemptsRemaining` | `integer` |
| `data.expiresAt` | `integer` |

> **When This Is Returned**
>
> When the verification message has been delivered too many times.

> **How to Handle**
>
> Start a new verification flow.

---

###### `OCV005`

|  |  |
| --- | --- |
| `message` | `"Verification not found"` |

> **When This Is Returned**
>
> When the 1-Click Verification has been deleted.

> **How to Handle**
>
> Start a new verification flow.

---

###### `OCV006`

|  |  |
| --- | --- |
| `message` | `"Unsupported channel"` |

> **When This Is Returned**
>
> When the channel submitted is not supported.

> **How to Handle**
>
> Start a new verification flow with a supported channel.

---

###### `OCV007`

|  |  |
| --- | --- |
| `message` | `"Verification expired"` |
| `data.attemptsRemaining` | `0` |
| `data.expiresAt` | `integer` |

> **When This Is Returned**
>
> When the 1-Click Verification has expired.

> **How to Handle**
>
> Start a new verification flow.

---

###### `OCV008`

|  |  |
| --- | --- |
| `message` | `"Autofill failed"` |

> **When This Is Returned**
>
> When the autofill channel fails for any reason.

> **How to Handle**
>
> Fall back to the silent (or SMS) channel.

---

###### `OCV009`

|  |  |
| --- | --- |
| `message` | `"Phone number country code is not supported."` |

> **When This Is Returned**
>
> When the phone number country code is not for the US (+1).

> **How to Handle**
>
> Start a new verification flow with a supported country code.

---

###### `OCV010`

|  |  |
| --- | --- |
| `message` | `"Silent failed"` |

> **When This Is Returned**
>
> When the silent channel fails for any reason.

> **How to Handle**
>
> Fall back to the SMS channel.

---

###### `OCV011`

|  |  |
| --- | --- |
| `message` | `"Autofill not eligible." \| "Silent not eligible."` |

> **When This Is Returned**
>
> When the device IP is not eligible for the autofill or silent channel.

> **How to Handle**
>
> Fall back to the silent or SMS channel.

---

Source: https://docs.verified.inc/reference/api/errors
Section: Reference — https://docs.verified.inc/reference.md
Previous: Endpoints — https://docs.verified.inc/reference/api/endpoints.md
Next: Types — https://docs.verified.inc/reference/api/types.md
