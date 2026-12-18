# Endpoints

> **Tip**
>
> Postman API documentation is available at [https://api.docs.verified.inc](https://api.docs.verified.inc/).

> **Use Sandbox for Development and Testing**
>
> **Please do all development work and testing against our [Sandbox](https://docs.verified.inc/reference/api/environments.md#sandbox) environment,** which returns mock data. You can use our [Production](https://docs.verified.inc/reference/api/environments.md#production) environment when you're ready to go live.

## Client SDK

### `POST /client/1-click`

[Run in Postman](https://api.docs.verified.inc/#cde4fdf8-1521-4da0-9280-094e1f550aa8)

> Create a (one time use) session key for the client SDK

|  |  |
| --- | --- |
| Method | `POST` |
| Path | `/client/1-click` |

> **Note**
>
> This endpoint is only relevant if you're using the **SDK** **integration type**.

#### Request

**POST /client/1-click Request Body**

```typescript
{
    verificationUuid?: string,
    phone?: string,
    email?: string,
    birthDate?: string,
    ssn4?: string,
    fullName?: {
        firstName?: string,
        middleName?: string,
        lastName?: string
    },
    address?: {
        line1?: string,
        line2?: string,
        city?: string,
        state?: string,
        zipCode?: string,
        country?: string
    }
}
```

| Property | Required? | Type | Format | Default | Description | Example |
| --- | --- | --- | --- | --- | --- | --- |
| `verificationUuid` | Optional | `string` | [Version 4 UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_(random)) | - | Unique identifier for a [`1ClickVerificationEntity`](https://docs.verified.inc/reference/api/types.md#1clickentity) that can be passed to the SDK to skip the phone entry and verification steps | `"487246b0-e68c-451d-be8e-45cea0b1c7a2"` |
| `phone` | Optional | `string` | [E.164](https://www.twilio.com/docs/glossary/what-e164) | - | User's phone number (in [E.164](https://www.twilio.com/docs/glossary/what-e164) format) | `"+12125550010"` |
| `email` | Optional | `string` | Email | - | User's email address | `"richard@piedpiper.net"` |
| `birthDate` | Optional | `string` | yyyy-MM-dd | - | User's birth date (in [Sandbox](https://docs.verified.inc/reference/api/environments.md#sandbox), this must be `"1989-08-01"` to pass validation) | `"1989-08-01"` |
| `ssn4` | Optional | `string` | 4 digits (0-9) | - | Last 4 digits of user's Social Security Number (in [Sandbox](https://docs.verified.inc/reference/api/environments.md#sandbox), this must be `"6789"` to pass validation) | `"6789"` |
| `fullName` | Optional | `object` | Object with keys for one or more child credentials listed below | - | Full name | `{ "firstName": "Richard" }` |
| ↳ `fullName.firstName` | Optional but Required with `fullName` | `string` | `cAse inSensiTive` | - | First name | `"Richard"` |
| ↳ `fullName.middleName` | Optional | `string` | `cAse inSensiTive` | - | Middle name | `"Harrison"` |
| ↳ `fullName.lastName` | Optional | `string` | `cAse inSensiTive` | - | Last name | `"Hendricks"` |
| `address` | Optional | `object` | Object with keys for one or more child credentials listed below | - | Address | `{ "line1": "5320 Newell Rd", "city": "Palo Alto", "state": "CA", "zipCode": "94303", "country": "US" }` |
| ↳ `address.line1` | Optional | `string` | `cAse inSensiTive` | - | Line 1 of address | `"5320 Newell Rd"` |
| ↳ `address.line2` | Optional | `string` | `cAse inSensiTive` | - | Line 2 of address | `""` |
| ↳ `address.city` | Optional | `string` | `cAse inSensiTive` | - | City of address | `"Palo Alto"` |
| ↳ `address.state` | Optional | `string` | - 2 letter abbreviation (last 2 characters of [ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) code for US state/territory) - Full state/territory name ([ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-1) subdivision name) | - | State of address | - `"CA"` - `"California"` |
| ↳ `address.zipCode` | Optional | `string` | - [ZIP Code](https://en.wikipedia.org/wiki/ZIP_Code) (5 digits, 0-9) - [ZIP+4](https://en.wikipedia.org/wiki/ZIP_Code#ZIP+4) (5 digits, 0-9 + `-` + 4 digits, 0-9) | - | ZIP Code of address | - `"94303"` - `"94303-2846"` |
| ↳ `address.country` | Optional | `string` | - 2 letter abbreviation ([ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) code, currently always `"US"`) - Full country name ([ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1) English short name, currently always `"United States of America"`) | - | Country of address | - `"US"` - `"United States of America"` |

> **Tip**
>
> If you don't have a user's phone number yet, call `POST /client/1-click` with an empty request body, and the SDK will prompt the user to enter their phone number.

#### Response

**POST /client/1-click Response Body**

```typescript
{
    sessionKey: string
}
```

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `sessionKey` | `string` | [Version 4 UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_(random)) | Session key that can be used (one time only) to initialize the SDK | `"86227634-bd2e-479d-9541-2c8e7e2e1f6d"` |

---

## 1-Click Verify

### `GET /1-click/verifications/device-ip`

> Get the IP address of a user's device

|  |  |
| --- | --- |
| Method | `GET` |
| Path | `/1-click/verifications/device-ip` |

#### Request

Call:

```text
GET /1-click/verifications/device-ip
```

**client side, from the user's device.**

> **Important**
>
> Unlike most Verified API endpoints, this is a public, unauthenticated endpoint. (Don't use your Verified API key, which you must only use server side.)
>
>
> **You should call this endpoint from the user's device, NOT your server,** so that it returns the user's device IP address, which you can use with other endpoints.

#### Response

**GET /1-click/verifications/device-ip Response Body**

```typescript
{
   deviceIp: string
}
```

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `deviceIp` | `string` | [IPv6 address](https://en.wikipedia.org/wiki/IPv6_address) | The IP address of the user's device | `::121:2555:0010` |

---

### `GET /1-click/verifications/channels`

> Check the availability of 1-Click Verify channels

|  |  |
| --- | --- |
| Method | `GET` |
| Path | `/1-click/verifications/channels?deviceIp={deviceIp}` |

#### Request

Call:

```text
GET /1-click/verifications/channels?deviceIp={deviceIp}
```

- For the `{deviceIp}` query parameter value:

  - Use the IP address of the user's device returned by `GET /1-click/verifications/device-ip`.

#### Response

**GET /1-click/verifications/channels Response Body**

```typescript
{
   channels: {
        autofill: {
            available: boolean, // = brandApproved && deviceIpEligible
            brandApproved: boolean,
            deviceIpEligible: boolean
        },
        silent: {
            available: boolean, // = brandApproved && deviceIpEligible
            brandApproved: boolean,
            deviceIpEligible: boolean
        },
        sms: {
            available: boolean, // = brandApproved, currently
            brandApproved: boolean
        },
        // Coming soon
        // email: {
        //     available: boolean, // = brandApproved, currently
        //     brandApproved: boolean
        // }
   }
}
```

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `channels` | `object` | Object with keys for all channels | Availability for all channels | - |
| `channels.autofill` | `object` | Object with keys for autofill channel | Availability for the autofill channel | `{ "available": boolean, // brandApproved && deviceIpEligible "brandApproved": boolean, "deviceIpEligible": boolean }` |
| `channels.autofill.available` | `boolean` | - | Whether the autofill channel is available (`= brandApproved && deviceIpEligible`) | `true` |
| `channels.autofill.brandApproved` | `boolean` | - | Whether your brand is approved for the autofill channel | `true` |
| `channels.autofill.deviceIpEligible` | `boolean` | - | Whether the user's device IP is eligible for the autofill channel | `true` |
| `channels.sms` | `object` | Object with keys for SMS channel | Availability for the SMS channel | `{ "available": boolean }` |
| `channels.sms.available` | `boolean` | - | Whether the SMS channel is available | `true` |
| `channels.email` | `object` | Object with keys for email channel | Availability for the email channel | `{ "available": boolean }` |
| `channels.email.available` | `boolean` | - | Whether the email channel is available | `true` |

---

### `POST /1-click/verifications`

> Begin a verification flow

|  |  |
| --- | --- |
| Method | `POST` |
| Path | `/1-click/verifications` |

#### Request

**POST /1-click/verifications Request Body**

```typescript
{
    channel: "autofill" | "silent" | "sms", // email coming soon
    deviceIp?: string, // required for autofill and silent channels
    phone?: string // required for silent and SMS channels, or if wanting to match user input to autofill output
}
```

| Property | Required? | Type | Format | Default | Description | Example |
| --- | --- | --- | --- | --- | --- | --- |
| `channel` | Required | **`enum`** Possible values: - `"autofill"` - `"silent"` - `"sms"` - `"email"` Coming Soon | `snake_case` | - | Channel used for verification | `"autofill"` |
| `deviceIp` | Optional but Required if `channel` is `"autofill"` or `"silent"` | `string` | [IPv6 address](https://en.wikipedia.org/wiki/IPv6_address) | - | IP address of user's device | `"::121:2555:0010"` |
| `phone` | Optional but Required if `channel` is `"silent"` or `"sms"` | `string` | [E.164](https://www.twilio.com/docs/glossary/what-e164) | - | User's phone number (in [E.164](https://www.twilio.com/docs/glossary/what-e164) format) | `"+12125550010"` |

#### Response

When `channel` is set to `autofill` or `silent`, the response will be an HTTP `302` redirect and a `Location` header with a URL value. You should pass this URL to your client, on the user's device, and handle it as described in the 1-Click Verify API Integration guide, [for autofill](https://docs.verified.inc/1-click-verify/guides/api-integration.md#2-try-autofill-channel) and [for silent](https://docs.verified.inc/1-click-verify/guides/api-integration.md#b-try-silent-channel). The end result will be as shown below.

Then `channel` is set to `sms`, the response body is directly as shown below.

**POST /1-click/verifications Response Body**

```typescript
{
    ...1ClickVerificationEntity // includes phone and verified status if autofill succeeds (and matches phone input if provided)
}
```

See [`1ClickVerificationEntity`](https://docs.verified.inc/reference/api/types.md#1clickverificationentity).

Here's an example with a verified status from the autofill channel:

**POST /1-click/verifications Response Body Example (verified)**

```typescript
{
    "uuid": "6232bdb2-5b92-405a-bf39-6147aef70ac1",
    "phone": "+12125550010",
    "channel": "autofill",
    "status": "verified",
    "verified": true,
    "createdAt": 1760053690000,
    "expiresAt": 1760053990000,
    "attemptsRemaining": 3
}
```

Here's an example with a pending status from the SMS channel:

**POST /1-click/verifications Response Body Example (pending)**

```typescript
{
    "uuid": "f5251850-496c-48cf-a4bd-d9d5ace22689",
    "phone": "+12125550010",
    "channel": "sms",
    "format": "linkAndCode",
    "status": "pending",
    "verified": false,
    "createdAt": 1760053695000,
    "expiresAt": 1760053995000,
    "attemptsRemaining": 3
}
```

---

### `POST /1-click/verifications/{uuid}/deliver`

> Deliver a verification message

|  |  |
| --- | --- |
| Method | `POST` |
| Path | `/1-click/verifications/{uuid}/deliver` |

#### Request

**POST /1-click/verifications/{uuid}/deliver Request Body**

```typescript
{
    format?: "code" | "link" | "codeAndLink" | "linkAndCode", // defaults to code
    redirectUrl?: string, // only relevant if link format is included
    redirectUserAfter?: "phoneVerification" | "infoConfirmation" // only relevant if link format is included
}
```

- For the `{uuid}` path parameter, use the value of the `uuid` included in the [`1ClickVerificationEntity`](https://docs.verified.inc/reference/api/types.md#1clickverificationentity) that's included in the response body of every 1-Click Verify endpoint.

| Property | Required? | Type | Format | Default | Description | Example |
| --- | --- | --- | --- | --- | --- | --- |
| `format` | Optional | **`enum`** Possible values: - `"code"` - `"link"` - `"codeAndLink"` - `"linkAndCode"` | `camelCase` | `"code"` | Format used for verification message (see Verification SMS Formats below) | `"linkAndCode"` |
| `redirectUrl` | Optional | `string` | [URL](https://url.spec.whatwg.org/) | Defined by the [**redirect URL**](https://docs.verified.inc/1-click-verify/guides/setup.md#redirect-url) brand setting in the [Dashboard](https://dashboard.verified.inc/) | Where 1-Click Verify redirects a user to (only relevant if link format is included) | `"https://hooli.com/verified/1-click/verify"` |
| `redirectUserAfter` | Optional | **`enum`** Possible values: - `"phoneVerification"` (redirect after 1-Click Verify) - `"infoConfirmation"` (redirect after hosted 1-Click Signup/Health) | `camelCase` | Defined by the [**redirect user after**](https://docs.verified.inc/1-click-verify/guides/setup.md#redirect-user-after) brand setting in the [Dashboard](https://dashboard.verified.inc/) | When a user is redirected to the redirect URL (only relevant if link format is included) | `"phoneVerification"` |

> **Verification SMS Formats**
>
> The content of the verification SMS depends on the format:
>
>
> | Format | `format` | SMS Template | SMS Example |
> | --- | --- | --- | --- |
> | Code Default | `code` | > Enter this code to verify for `{Brand Name}`: 111111 | > Enter this code to verify for Hooli: 111111 |
> | Link | `link` | > Click this link to verify for `{Brand Name}`: [https://1-click.verified.inc/abcd1234](https://1-click.verified.inc/abcd1234) | > Click this link to verify for Hooli: [https://1-click.verified.inc/abcd1234](https://1-click.verified.inc/abcd1234) |
> | Code and Link | `codeAndLink` | > Enter this code to verify for `{Brand Name}`: 111111 > > > > Or, click this link: [https://1-click.verified.inc/abcd1234](https://1-click.verified.inc/abcd1234) | > Enter this code to verify for Hooli: 111111 > > > > Or, click this link: [https://1-click.verified.inc/abcd1234](https://1-click.verified.inc/abcd1234) |
> | Link and Code | `linkAndCode` | > Click this link to verify for `{Brand Name}`: [https://1-click.verified.inc/abcd1234](https://1-click.verified.inc/abcd1234) > > > > Or, enter this code: 111111 | > Click this link to verify for Hooli: [https://1-click.verified.inc/abcd1234](https://1-click.verified.inc/abcd1234) > > > > Or, enter this code: 111111 |

#### Response

**POST /1-click/verifications/{uuid}/deliver Response Body**

```typescript
{
    ...1ClickVerificationEntity
}
```

See [`1ClickVerificationEntity`](https://docs.verified.inc/reference/api/types.md#1clickverificationentity). Here's an example:

**POST /1-click/verifications/{uuid}/deliver Response Body Example**

```typescript
{
    "uuid": "f5251850-496c-48cf-a4bd-d9d5ace22689",
    "phone": "+12125550010",
    "channel": "sms",
    "format": "linkAndCode",
    "status": "sending",
    "verified": false,
    "createdAt": 1760053695000,
    "expiresAt": 1760053995000,
    "attemptsRemaining": 3
}
```

---

### `POST /1-click/verifications/{uuid}/verify`

> Verify a user submitted verification code

|  |  |
| --- | --- |
| Method | `POST` |
| Path | `/1-click/verifications/{uuid}/verify` |

#### Request

**POST /1-click/verifications/{uuid}/verify Request Body**

```typescript
{
    code: string
}
```

- For the `{uuid}` path parameter, use the value of the `uuid` included in the [`1ClickVerificationEntity`](https://docs.verified.inc/reference/api/types.md#1clickverificationentity) that's included in the response body of every 1-Click Verify endpoint.

| Property | Required? | Type | Format | Default | Description | Example |
| --- | --- | --- | --- | --- | --- | --- |
| `code` | Required | `string` | 6 digits (0-9) | - | User submitted verification code | `"111111"` |

#### Response

**POST /1-click/verifications/{uuid}/verify Response Body**

```typescript
{
    ...1ClickVerificationEntity
}
```

See [`1ClickVerificationEntity`](https://docs.verified.inc/reference/api/types.md#1clickverificationentity). Here's an example:

**POST /1-click/verifications/{uuid}/verify Response Body Example**

```typescript
{
    "uuid": "f5251850-496c-48cf-a4bd-d9d5ace22689",
    "phone": "+12125550010",
    "channel": "sms",
    "format": "linkAndCode",
    "status": "verified",
    "verified": true,
    "createdAt": 1760053695000,
    "expiresAt": 1760053995000,
    "deliveredAt": 1760053699054,
    "verifiedAt": 1760053705000,
    "attemptsRemaining": 2
}
```

---

### `GET /1-click/verifications/{uuid}`

> Check the status of a verification flow

|  |  |
| --- | --- |
| Method | `GET` |
| Path | `/1-click/verifications/{uuid}` |

#### Request

Call:

```text
GET /1-click/verifications/{uuid}
```

- For the `{uuid}` path parameter:

  - If the user comes from a redirect, use the value of the `verificationUuid` included as a URL parameter on the redirect URL.
  - Otherwise, use the value of the `uuid` included in the [`1ClickVerificationEntity`](https://docs.verified.inc/reference/api/types.md#1clickverificationentity) that's included in the response body of a relevant 1-Click Verify endpoint.

#### Response

**GET /1-click/verifications/{uuid} Response Body**

```typescript
{
    ...1ClickVerificationEntity
}
```

See [`1ClickVerificationEntity`](https://docs.verified.inc/reference/api/types.md#1clickverificationentity). Here's an example:

**GET /1-click/verifications Response Body Example**

```typescript
{
    "uuid": "f5251850-496c-48cf-a4bd-d9d5ace22689",
    "phone": "+12125550010",
    "channel": "sms",
    "format": "link",
    "status": "verified",
    "createdAt": 1760053695000,
    "expiresAt": 1760053995000,
    "verifiedAt": 1760053705000
}
```

---

## 1-Click Signup

### `POST /1-click`

[Run in Postman](https://api.docs.verified.inc/#6e50c931-255c-4318-9b82-020d6661f6a7)

> Begin a 1-Click Signup flow

|  |  |
| --- | --- |
| Method | `POST` |
| Path | `/1-click` |

> **Note**
>
> This endpoint is only relevant if you're using the **API** **integration type**.

#### Request

**POST /1-click Request Body**

```typescript
{
    identityUuid?: string,
    verificationUuid?: string,
    phone?: string,
    email?: string,
    deviceIp?: string,
    birthDate?: string,
    ssn4?: string,
    fullName?: {
        firstName?: string,
        middleName?: string,
        lastName?: string
    },
    address?: {
        line1?: string,
        line2?: string,
        city?: string,
        state?: string,
        zipCode?: string,
        country?: string
    },
    credentialRequests?: CredentialRequest[]
}
```

| Property | Required? | Type | Format | Default | Description | Example |
| --- | --- | --- | --- | --- | --- | --- |
| `identityUuid` | Optional | `string` | [Version 4 UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_(random)) | - | Unique identifier for a [`1ClickEntity`](https://docs.verified.inc/reference/api/types.md#1clickentity) that can be passed to hydrate data from an existing 1-Click Signup flow | `"7a57b225-7abb-499d-9b74-0934d15bc826"` |
| `verificationUuid` | Optional but Required if `phone` is not included | `string` | [Version 4 UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_(random)) | - | Unique identifier for a [`1ClickVerificationEntity`](https://docs.verified.inc/reference/api/types.md#1clickentity) that can be passed to hydrate a verified phone number | `"487246b0-e68c-451d-be8e-45cea0b1c7a2"` |
| `phone` | Optional but Required if `verificationUuid` is not included | `string` | [E.164](https://www.twilio.com/docs/glossary/what-e164) | - | User's phone number (in [E.164](https://www.twilio.com/docs/glossary/what-e164) format) | `"+12125550010"` |
| `email` | Optional | `string` | Email | - | User's email address | `"richard@piedpiper.net"` |
| `deviceIp` | Optional | `string` | [IPv6 address](https://en.wikipedia.org/wiki/IPv6_address) | - | IP address of user's device (which you can get using [`GET /1-click/verifications/device-ip`](https://docs.verified.inc/reference/api/endpoints.md#get-1-click-verifications-device-ip)) | `"::121:2555:0010"` |
| `birthDate` | Optional | `string` | yyyy-MM-dd | - | Birth date | `"1989-08-01"` |
| `ssn4` | Optional | `string` | 4 digits (0-9) | - | Last 4 digits of Social Security Number | `"6789"` |
| `fullName` | Optional | `object` | Object with keys for one or more child credentials listed below | - | Full name | `{ "firstName": "Richard", "lastName": "Hendricks" }` |
| ↳ `fullName.firstName` | Optional | `string` | `cAse inSensiTive` | - | First name | `"Richard"` |
| ↳ `fullName.middleName` | Optional | `string` | `cAse inSensiTive` | - | Middle name | `"Harrison"` |
| ↳ `fullName.lastName` | Optional | `string` | `cAse inSensiTive` | - | Last name | `"Hendricks"` |
| `address` | Optional | `object` | Object with keys for one or more child credentials listed below | - | Address | `{ "line1": "5320 Newell Rd", "city": "Palo Alto", "state": "CA", "zipCode": "94303", "country": "US" }` |
| ↳ `address.line1` | Optional | `string` | `cAse inSensiTive` | - | Line 1 of address | `"5320 Newell Rd"` |
| ↳ `address.line2` | Optional | `string` | `cAse inSensiTive` | - | Line 2 of address | `""` |
| ↳ `address.city` | Optional | `string` | `cAse inSensiTive` | - | City of address | `"Palo Alto"` |
| ↳ `address.state` | Optional | `string` | - 2 letter abbreviation (last 2 characters of [ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) code for US state/territory) - Full state/territory name ([ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-1) subdivision name) | - | State of address | - `"CA"` - `"California"` |
| ↳ `address.zipCode` | Optional | `string` | - [ZIP Code](https://en.wikipedia.org/wiki/ZIP_Code) (5 digits, 0-9) - [ZIP+4](https://en.wikipedia.org/wiki/ZIP_Code#ZIP+4) (5 digits, 0-9 + `-` + 4 digits, 0-9) | - | ZIP Code of address | - `"94303"` - `"94303-2846"` |
| ↳ `address.country` | Optional | `string` | - 2 letter abbreviation ([ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) code, currently always `"US"`) - Full country name ([ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1) English short name, currently always `"United States of America"`) | - | Country of address | - `"US"` - `"United States of America"` |
| `credentialRequests` | Optional | `CredentialRequest[]` | See [`CredentialRequest`](https://docs.verified.inc/reference/api/types.md#credentialrequest) | Defined by the **default credential requests** brand setting in the [Dashboard](https://dashboard.verified.inc/) | List of [`CredentialRequest`](https://docs.verified.inc/reference/api/types.md#credentialrequest) objects (which encode which [credentials](https://docs.verified.inc/reference/data/outputs.md#credentials) you're asking for): an empty array tells us to source only [metadata](https://docs.verified.inc/reference/data/outputs.md#metadata), no credentials | See [`CredentialRequest` example](https://docs.verified.inc/reference/api/types.md#example-credentialrequest) |

> **Unknown Fields Are Rejected**
>
> The request body accepts only the fields listed above. A request with any other top-level field, including a different casing of a valid one (for example `birthdate` instead of `birthDate`), is rejected with a `400` whose message names the field and the closest valid one:
>
>
>
>
> ```text
> "birthdate" is not a valid field. Did you mean "birthDate"?
> ```

##### Default Credential Requests

If you don't include `credentialRequests` in the request body, the [default credential requests](https://docs.verified.inc/1-click-signup/guides/setup.md#default-credential-requests) setting for your brand will apply. For reference, the standard credential requests (see [here](https://docs.verified.inc/1-click-signup/guides/setup.md#default-credential-requests) in the Setup guide) include the [core KYC data points](https://docs.verified.inc/reference/data/outputs.md#core-data), all set to optional:

**Standard Credential Requests in Code**

**Standard Credential Requests**

```typescript
[
    {
        "type": "FullNameCredential",
        "children": [
            {
                "type": "FirstNameCredential"
            },
            {
                "type": "MiddleNameCredential"
            },
            {
                "type": "LastNameCredential"
            }
        ]
    },
    {
        "type": "PhoneCredential"
    },
    {
        "type": "AddressCredential",
        "multi": true,
        "children": [
            {
                "type": "Line1Credential"
            },
            {
                "type": "Line2Credential"
            },
            {
                "type": "CityCredential"
            },
            {
                "type": "StateCredential"
            },
            {
                "type": "ZipCodeCredential"
            },
            {
                "type": "CountryCredential"
            }
        ]
    },
    {
        "type": "BirthDateCredential",
    },
    {
        "type": "SsnCredential",
    }
]
```

> **An Empty Array Means Metadata Only**
>
> If you pass an empty array for `credentialRequests`, we'll source only [metadata](https://docs.verified.inc/reference/data/outputs.md#metadata), not any [credentials](https://docs.verified.inc/reference/data/outputs.md#credentials). This is how you can source metadata only, if that's relevant for your use case. _You can do this without verifying the user's phone number, though you **must** verify their phone number before sourcing any credentials._

#### Response

**POST /1-click Response Body**

```typescript
{
    uuid: string,
    identity: 1ClickEntity
}
```

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `uuid` | `string` | [Version 4 UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_(random)) | Unique identifier for the [`1ClickEntity`](https://docs.verified.inc/reference/api/types.md#1clickentity) that will be returned at the end of the 1-Click Signup flow | `"535dba63-d4bd-442a-b3f6-21b785260a08"` |
| `identity` | `1ClickEntity` | See [`1ClickEntity`](https://docs.verified.inc/reference/api/types.md#1clickentity) | A [`1ClickEntity`](https://docs.verified.inc/reference/api/types.md#1clickentity) object, which contains the user's verified data and metadata about it | See [`1ClickEntity` example](https://docs.verified.inc/reference/api/types.md#example-1clickentity) |

---

### `GET /1-click`

[Run in Postman](https://api.docs.verified.inc/#e80daa1e-5337-4f6f-b769-d46a9bc72e0c)

> Get data for a user who has completed a 1-Click Signup flow

|  |  |
| --- | --- |
| Method | `GET` |
| Path | `/1-click/{identityUuid}` |

#### Request

Call:

```text
GET /1-click/{identityUuid}
```

- For the `{identityUuid}` path parameter, use the value of the `identityUuid` returned by the SDK or included as a URL parameter on the redirect URL.

#### Response

**GET /1-click Response Body**

```typescript
{
    ...1ClickEntity
}
```

See [`1ClickEntity`](https://docs.verified.inc/reference/api/types.md#1clickentity).

---

## 1-Click Health

### `POST /1-click/health`

[Run in Postman](https://api.docs.verified.inc/#6e50c931-255c-4318-9b82-020d6661f6a7)

> Begin a 1-Click Health flow (for autofill, check, or both)

|  |  |
| --- | --- |
| Method | `POST` |
| Path | `/1-click/health` |

> **Note**
>
> This endpoint is only relevant if you're using the **API** **integration type**.

#### Request

**POST /1-click/health Request Body**

```typescript
{
    checkAfterAutofill?: boolean, // default defined by the Check After Autofill brand setting in the Verified Dashboard
    provider?: {
        npi: string // default defined by the Providers brand setting in the Verified Dashboard
    },
    identityUuid?: string, // from 1-Click Signup response body
    externalReference?: string, // optional: your own reference string, to be included in responses
    fullName?: {
        firstName?: string, // required if no identityUuid
        middleName?: string,
        lastName?: string // required if no identityUuid
    },
    birthDate?: string, // required if no identityUuid
    address?: {
        line1?: string,
        line2?: string,
        city?: string,
        state?: string,
        zipCode?: string,
        country?: string
    },
    sex?: string,
    ssn?: string,
    payer?: {
        id?: string, // specifies payer (or payer group)
        name?: string, // searches for payer (or payer group): only use if id is not known
    },
    memberId?: string,
    serviceCodes?: {
        serviceTypeCodes?: string[],
        procedureCodes?: {
            code: string,
            qualifier?: string,
            modifiers?: string[]
        }[]
    }
}
```

| Property | Required? | Type | Format | Default | Description | Example |
| --- | --- | --- | --- | --- | --- | --- |
| `checkAfterAutofill` | Optional | `boolean` | - | Defined by the [Check After Autofill](https://docs.verified.inc/1-click-health/guides/setup.md#check-after-autofill) setting | Whether to automatically run an eligibility check for an autofilled health insurance plan | `true` |
| `provider` | Optional | `object` | Object with key listed below | - | Provider information | `{ "npi": "0123456789" }` |
| ↳ `provider.npi` | Required (if `provider` object is included) | `string` | 10 digits (0-9) | Defined by [Providers](https://docs.verified.inc/1-click-health/guides/setup.md#providers) setting | [National Provider Identifier](https://www.cms.gov/regulations-and-guidance/administrative-simplification/nationalprovidentstand) | `"0123456789"` |
| `identityUuid` | Optional | `string` | [Version 4 UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_(random)) | - | Unique identifier for the [`1ClickEntity`](https://docs.verified.inc/reference/api/types.md#1clickentity) that will be returned at the end of the 1-Click Signup flow | `"535dba63-d4bd-442a-b3f6-21b785260a08"` |
| `externalReference` | Optional | `string` | 1–256 characters | - | Your own reference string, echoed from `POST /1-click/health` request body if included | `"appointment-1042"` |
| `fullName` | Optional but Required if no `identityUuid` | `object` | Object with keys for one or more child credentials listed below | - | Full name | `{ "firstName": "Richard", "lastName": "Hendricks" }` |
| ↳ `fullName.firstName` | Optional but Required if no `identityUuid` | `string` | `cAse inSensiTive` | - | First name | `"Richard"` |
| ↳ `fullName.middleName` | Optional | `string` | `cAse inSensiTive` | - | Middle name | `"Harrison"` |
| ↳ `fullName.lastName` | Optional but Required if no `identityUuid` | `string` | `cAse inSensiTive` | - | Last name | `"Hendricks"` |
| `birthDate` | Optional but Required if no `identityUuid` | `string` | yyyy-MM-dd | - | Birth date | `"1989-08-01"` |
| `address` | Optional | `object` | Object with keys for one or more child credentials listed below | - | Address | `{ "line1": "5320 Newell Rd", "city": "Palo Alto", "state": "CA", "zipCode": "94303", "country": "US" }` |
| ↳ `address.line1` | Optional | `string` | `cAse inSensiTive` | - | Line 1 of address | `"5320 Newell Rd"` |
| ↳ `address.line2` | Optional | `string` | `cAse inSensiTive` | - | Line 2 of address | `""` |
| ↳ `address.city` | Optional | `string` | `cAse inSensiTive` | - | City of address | `"Palo Alto"` |
| ↳ `address.state` | Optional | `string` | 2 letter abbreviation (last 2 characters of [ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) code for US state/territory) | - | State of address | `"CA"` |
| ↳ `address.zipCode` | Optional | `string` | [ZIP Code](https://en.wikipedia.org/wiki/ZIP_Code) (5 digits, 0-9) | - | ZIP Code of address | `"94303"` |
| ↳ `address.country` | Optional | `string` | 2 letter abbreviation ([ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) code, currently always `"US"`) | - | Country of address | `"US"` |
| `sex` | Optional | **`enum`** Possible values: - `"Male"` - `"Female"` - `"Non-Binary"` | `Title Case` | - | Sex | `"Male"` |
| `ssn` | Optional | `string` | 9 digits (0-9) | - | Social Security Number | `"000456789"` |
| `payer` | Optional | `object` | Object with key described below | - | Payer (or payer group) for insurance autofill and/or eligibility check | - |
| ↳ `payer.id` | Optional | `string` | - | - | Payer (or payer group) ID for insurance autofill and/or eligibility check: see [supported payers](https://docs.verified.inc/1-click-health/supported-payers.md) | `"VERIFIED_MEDICARE"` |
| ↳ `payer.name` | Optional | `string` | - | - | Payer (or payer group) name for insurance autofill and/or eligibility check: see [supported payers](https://docs.verified.inc/1-click-health/supported-payers.md) (only use if payer ID is not known) | `"Aetna"` |
| `memberId` | Optional | `string` | - | - | Member ID for eligibility check | `"A484069"` |
| `serviceCodes` | Optional | `object` | Object with key described below | - | Service codes for autofill and/or check | - |
| ↳ `serviceTypeCodes` | Optional | `string[]` | Array of `string`s | `["30"]` | List of [X12 service type codes](https://x12.org/codes/service-type-codes) for patient service | `["47", "AL", "F6"]` |
| ↳ `procedureCodes` | Optional | `object[]` | Array of `object`s | `"30"` | [National Provider Identifier](https://www.cms.gov/regulations-and-guidance/administrative-simplification/nationalprovidentstand) | `[ { "code": "99213", "qualifier": "HC", "modifiers": ["25"] } ]` |
| ↳ ↳ `procedureCodes[i]` | Optional | `object` | Object with keys described below | - | [National Provider Identifier](https://www.cms.gov/regulations-and-guidance/administrative-simplification/nationalprovidentstand) | `{ "code": "99213", "qualifier": "HC", "modifiers": ["25"] }` |
| ↳ ↳ ↳ `procedureCodes[i].code` | Required (if `procedureCodes` object is included) | `string` | - 5 digits (for CPT code) - 1 letter and 4 digits (for HCPCS code) | - | [CPT or HCPCS procedure code](https://www.cms.gov/medicare/regulations-guidance/physician-self-referral/list-cpt-hcpcs-codes) | `"99213""` |
| ↳ ↳ ↳ `procedureCodes[i].qualifier` | Optional | **`string enum`** Possible values: - `"AD"`: American Dental Association Codes) - `"CJ"`: Current Procedural Terminology (CPT) Codes - `"HC"`: Health Care Financing Administration Common Procedural Coding System (HCPCS) Codes - `"ID"`: International Classification of Diseases, 9th Revision, Clinical Modification (ICD-9-CM) - Procedure - `"IV"`: Home Infusion EDI Coalition (HIEC) Product/Service Code - `"N4"`: National Drug Code in 5-4-2 Format - `"ZZ"`: Mutually Defined Code identifying the type/source of the procedureCode. You can set this to AD - , CJ - , HC - , ID - , IV - , N4 - , or ZZ - . | 2 letters | `"HC"` | Type or source of procedure code | `"HC"` |
| ↳ ↳ ↳ `procedureCodes[i].modifiers` | Optional | `string[]` | Array of `string`s | - | Array of [medical coding modifiers](https://www.aapc.com/resources/what-are-medical-coding-modifiers?srsltid=AfmBOoqpfNXqsgfTYsbnXiHBVGhUOJbewkkGbe4r98wp8tCDGPtiztjv) | `["25"]` |

#### Response

**POST /1-click/health Response Body**

```typescript
{
    healthDataUuid: string,
    externalReference?: string, // your own reference string, included if passed to POST /1-click/health
    status: "PENDING" | "PROCESSING" | "SUCCEEDED" | "FAILED" | "PARTIAL"
}
```

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `healthDataUuid` | `string` | [Version 4 UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_(random)) | Unique identifier for the [`1ClickHealthEntity`](https://docs.verified.inc/reference/api/types.md#1clickhealthentity) that will be returned at the end of the 1-Click Health flow | `"9e12fe5b-5bb8-410a-ac6b-6e053e4c7e8d"` |
| `externalReference` | `string` | 1–256 characters | Your own reference string, echoed from `POST /1-click/health` request body if included | `"appointment-1042"` |
| `status` | **`enum`** Possible values: - `"PENDING"` - `"PROCESSING"` - `"SUCCEEDED"` - `"FAILED"` - `"PARTIAL"` | `UPPER_SNAKE_CASE` | Status of the 1-Click Health flow | `"PROCESSING"` |

---

### `GET /1-click/health`

[Run in Postman](https://api.docs.verified.inc/#e80daa1e-5337-4f6f-b769-d46a9bc72e0c)

> Get data for a user who has completed a 1-Click Health flow

|  |  |
| --- | --- |
| Method | `GET` |
| Path | `/1-click/health/{healthDataUuid}` |

#### Request

Call:

```text
GET /1-click/health/{healthDataUuid}
```

- For the `{healthDataUuid}` path parameter, use the value of the `healthDataUuid` returned by the SDK or `POST /1-click/health`.

#### Response

**GET /1-click/health Response Body**

```typescript
{
    ...1ClickHealthEntity
}
```

See [`1ClickHealthEntity`](https://docs.verified.inc/reference/api/types.md#1clickhealthentity).

---

### `GET /1-click/health/payers`

[Run in Postman](https://api.docs.verified.inc/#e80daa1e-5337-4f6f-b769-d46a9bc72e0c)

> Get all supported payers for 1-Click Health

|  |  |
| --- | --- |
| Method | `GET` |
| Path | `/1-click/health/payers` |

#### Request

Call:

```text
GET /1-click/health/payers
```

You can optionally include query parameters, for example:

```text
GET /1-click/health/payers?$search=aetna&$limit=10&$skip=0&$paginate=true
```

| Property | Required? | Type | Format | Default | Description | Example |
| --- | --- | --- | --- | --- | --- | --- |
| `$search` | Optional | `string` | - | - | Search by payer name or ID | `aetna` |
| `$limit` | Optional | `integer` | - | 10 | Number of payers per page | `100` |
| `$skip` | Optional | `integer` | - | 0 | Number of payers to skip | `25` |
| `$paginate` | Optional | `boolean` | - | - | Whether to return paginated results | `true` |

> **Note**
>
> **This endpoint is unauthenticated.**

#### Response

Without query parameters, the response body will be unpaginated:

**GET /1-click/health/payers Response Body (unpaginated)**

```typescript
[
    ...Payer
]
```

See [`Payer`](https://docs.verified.inc/reference/api/types.md#payer). This includes all [supported payers](https://docs.verified.inc/1-click-health/supported-payers.md).

With query parameters, the response body will be paginated:

**GET /1-click/health/payers?... Response Body (paginated)**

```typescript
{
    total: integer,
    limit: integer,
    skip: integer,
    data: [
        ...Payer
    ],
}
```

This includes (under `data`) an array of payer objects for all [supported payers](https://docs.verified.inc/1-click-health/supported-payers.md) that match the query, with keys as described in the table below.

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `total` | `integer` | - | Number of payers | `3460` |
| `limit` | `integer` | - | Number of payers per page | `100` |
| `skip` | `integer` | - | Number of payers to skip | `25` |
| `data` | `Payer[]` | Array of `Payer`s | Payers that match submitted query | - |
| `data[i]` | `Payer` | See [`Payer`](https://docs.verified.inc/reference/api/types.md#payer) | Payer | See `Payer` [Example](https://docs.verified.inc/reference/api/types.md#example-payer) |

---

### `POST /1-click/health/batches`

> Refresh insurance, or find insurance, for up to 10,000 patients you already have

|  |  |
| --- | --- |
| Method | `POST` |
| Path | `/1-click/health/batches` |

See [step 5 of the API Integration guide](https://docs.verified.inc/1-click-health/guides/api-integration.md#5-optional-refresh-insurance-in-batches) for how a batch works.

#### Request

**POST /1-click/health/batches Request Body**

```json
{
    "autofill": "if_needed",
    "patients": [
        {
            "externalReference": "patient-1042",
            "fullName": { "firstName": "Richard", "lastName": "Hendricks" },
            "birthDate": "1989-08-01",
            "memberId": "A484069",
            "payer": { "id": "60054" }
        },
        {
            "externalReference": "patient-1043",
            "fullName": { "firstName": "Monica", "lastName": "Hall" },
            "birthDate": "1990-01-01"
        }
    ]
}
```

| Property | Required? | Type | Format | Default | Description | Example |
| --- | --- | --- | --- | --- | --- | --- |
| `autofill` | Optional | **`enum`** Possible values: - `"if_needed"` - `"always"` - `"never"` | `snake_case` | `"if_needed"` | When to run an insurance autofill to find the current plan: only when the plan on file is not confirmed active, for every patient, or never | `"always"` |
| `patients` | Required | `object[]` | Object with keys described below | - | 1 to 10,000 patients | - |
| `patients[i].externalReference` | Required | `string` | 1–256 characters | - | Your own reference for the patient, unique in the batch (included in response) | `"patient-1042"` |
| `patients[i].fullName`, `birthDate`, `sex`, `address` | Optional | As on `POST /1-click/health` | As on `POST /1-click/health` | - | Needed to autofill a plan (`fullName` and `birthDate` are enough, but include at least `address.state` or `address.zipCode` if possible) | - |
| `patients[i].memberId`, `payer` | Optional | As on `POST /1-click/health` | As on `POST /1-click/health` | - | The plan on file, checked before any autofill | - |
| `patients[i].serviceCodes`, `provider` | Optional | As on `POST /1-click/health` | As on `POST /1-click/health` | - | Service codes and provider information | - |

Each patient needs `fullName` and `birthDate`, or `memberId` and `payer`. A patient never takes `ssn`, `identityUuid` or `checkAfterAutofill`; sending any of them gives a `400`.

#### Response

`202 Accepted`:

**POST /1-click/health/batches Response Body**

```json
{
    "batchUuid": "3f6d2f7e-9a54-4c0b-8a43-2f0c1c8b5d10",
    "status": "PENDING",
    "autofill": "if_needed",
    "total": 2
}
```

If any patient is invalid, nothing is created. The `400` lists every invalid patient by its position in `patients`, with one of these codes: `DUPLICATE_EXTERNAL_REFERENCE`, `MISSING_PATIENT_IDENTITY`, `MEMBER_ID_WITHOUT_PAYER`, `UNKNOWN_PROVIDER_NPI`. Errors never contain patient data.

**POST /1-click/health/batches Error Response Body**

```json
{
    "name": "BadRequest",
    "message": "Invalid patients",
    "code": 400,
    "errors": [
        { "index": 1, "code": "MEMBER_ID_WITHOUT_PAYER", "message": "memberId requires a payer id or name" }
    ]
}
```

---

### `GET /1-click/health/batches/{batchUuid}`

> Get a batch's progress

|  |  |
| --- | --- |
| Method | `GET` |
| Path | `/1-click/health/batches/{batchUuid}` |

#### Response

**GET /1-click/health/batches/{batchUuid} Response Body**

```json
{
    "batchUuid": "3f6d2f7e-9a54-4c0b-8a43-2f0c1c8b5d10",
    "status": "RUNNING",
    "autofill": "if_needed",
    "total": 2,
    "counts": { "UNCHANGED": 1, "CHANGED": 0, "FOUND": 0, "ENDED": 0, "NOT_FOUND": 0, "SKIPPED": 0, "FAILED": 0 },
    "createdAt": 1796000000000,
    "items": [
        { "externalReference": "patient-1042", "status": "COMPLETED", "outcome": "UNCHANGED" },
        { "externalReference": "patient-1043", "status": "PROCESSING" }
    ]
}
```

- `status`: `PENDING`, `RUNNING` or `COMPLETED`; `completedAt` is set once every patient has finished.
- `items` lists every patient in request order, with `status` `PENDING`, `PROCESSING` or `COMPLETED`, and the `outcome` once completed.
- No patient data. A batch of another brand, or one already deleted, is `404`.

---

### `GET /1-click/health/batches/{batchUuid}/results`

> Get the result of each finished patient

|  |  |
| --- | --- |
| Method | `GET` |
| Path | `/1-click/health/batches/{batchUuid}/results` |

#### Request

| Query parameter | Description |
| --- | --- |
| `$limit` | Results per page, 1 to 100 (default 100) |
| `$skip` | Results to skip (default 0) |
| `outcome` | Only results with this outcome, for example `CHANGED` |

#### Response

**GET /1-click/health/batches/{batchUuid}/results Response Body**

```json
{
    "total": 1,
    "limit": 100,
    "skip": 0,
    "data": [
        {
            "batchUuid": "3f6d2f7e-9a54-4c0b-8a43-2f0c1c8b5d10",
            "externalReference": "patient-1042",
            "outcome": "UNCHANGED",
            "onFile": { "memberId": "A484069", "payer": { "id": "60054" } },
            "healthDataUuid": "9e12fe5b-5bb8-410a-ac6b-6e053e4c7e8d",
            "status": "SUCCEEDED",
            "results": [{ "memberId": "A484069", "payer": { "name": "Aetna" } }],
            "errors": []
        }
    ]
}
```

| Property | Description |
| --- | --- |
| `outcome` | `UNCHANGED`, `CHANGED`, `FOUND`, `ENDED`, `NOT_FOUND`, `SKIPPED` or `FAILED`; see Outcomes |
| `changes` | With `CHANGED`: `MEMBER_ID`, `PAYER` and/or `ADDED_PLAN` |
| `reason` | With `SKIPPED`: `MEDICARE` or `NO_PLAN_ON_FILE`. With `FAILED`: `PAYER_UNAVAILABLE`, `INVALID_REQUEST` or `PROVIDER_ERROR` |
| `onFile` | The member ID and payer you sent, when you sent them |
| `healthDataUuid`, `status`, `results`, `errors` | As on `GET /1-click/health`: the autofill's when one ran, otherwise the check's |
| `onFileEligibility` | The check's eligibility for the plan on file, when an autofill's plans are in `results` |

Only finished patients are listed, in request order. Results are kept for 14 days after the batch completes.

##### Outcomes

| `outcome` | Meaning | `changes` / `reason` |
| --- | --- | --- |
| `UNCHANGED` | The plan on file is active, or the autofill found the same plan | - |
| `CHANGED` | The autofill found a plan other than the one on file, or (with `"always"`) another plan beside it | `changes`: `MEMBER_ID`, `PAYER`, `ADDED_PLAN` |
| `FOUND` | No plan on file, and the autofill found one | - |
| `ENDED` | The payer says the plan on file is inactive, and no other plan was found | - |
| `NOT_FOUND` | The payer did not find the member, or there was no plan on file, and no plan was found | - |
| `SKIPPED` | Not checked | `reason`: `MEDICARE` (traditional Medicare), `NO_PLAN_ON_FILE` (no plan on file with `"never"`) |
| `FAILED` | We couldn't get an answer | `reason`: `PAYER_UNAVAILABLE` (the payer stayed down after retries; safe to retry and not billed), `INVALID_REQUEST`, `PROVIDER_ERROR` |

## Settings

These endpoints allow you to manage your settings programmatically (rather than manually through the [Dashboard](https://dashboard.verified.inc/)). Settings are defined within an [environment](https://docs.verified.inc/reference/api/environments.md), so to configure them in both Sandbox and Production, you need to use the appropriate API key and base URL for each environment.

> **Info**
>
> The path pattern is `/settings/{scope}/{product}/{resource}`.
>
>
> Currently, we support the `brand` scope, `health` product (for 1-Click Health), and `network-rules` resource.

### Network Rules

> Manage the [network rules](https://docs.verified.inc/1-click-health/guides/setup.md#network-rules) that produce the `network` objects (of [`NetworkDecision`](https://docs.verified.inc/reference/api/types.md#networkdecision) type) in 1-Click Health results

These endpoints are equivalent to the Network Rules section of the [Dashboard](https://dashboard.verified.inc/): a rule written here and a rule written there are indistinguishable, and the same validation applies to both.

> **Example Use**
>
> You can keep your payer network mapping (and anything you attach to it in `metadata`, such as an internal package or plan ID) in your own system and use these endpoints to update the network rules whenever anything changes.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/settings/brand/health/network-rules` | List your brand's network rules |
| `GET` | `/settings/brand/health/network-rules/{uuid}` | Retrieve one network rule |
| `POST` | `/settings/brand/health/network-rules` | Create one network rule, or several at once |
| `POST` | `/settings/brand/health/network-rules/replace` | Replace all of your brand's network rules in one call |
| `PATCH` | `/settings/brand/health/network-rules/{uuid}` | Update a network rule |
| `DELETE` | `/settings/brand/health/network-rules/{uuid}` | Delete a network rule |

#### Rule Object

Every endpoint returns network rules as [`NetworkRule`](https://docs.verified.inc/reference/api/types.md#networkrule) objects with four additional properties that only the Network Rules endpoints expose:

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `number` | `integer` | Positive integer | Per-brand sequence number in creation order. Assigned by Verified, never changes, never reused. Used for the default `name` (`"Rule 7"`) | `7` |
| `enabled` | `boolean` | - | Whether the rule is applied. A disabled rule is stored but never matches | `true` |
| `createdAt` | `integer` | Unix epoch, milliseconds | When the rule was created | `1790000000000` |
| `updatedAt` | `integer` | Unix epoch, milliseconds | When the rule was last updated | `1790000000000` |

#### Rule Body

- `POST` (create) and `POST .../replace` take rule bodies.
- `PATCH` takes any subset of the same properties.
- `uuid`, `number`, `createdAt` and `updatedAt` are assigned by Verified and are rejected if sent.

| Property | Required? | Type | Format | Default | Description | Example |
| --- | --- | --- | --- | --- | --- | --- |
| `status` | Required | `enum` | `"IN_NETWORK"` \| `"OUT_OF_NETWORK"` \| `"INDETERMINATE"` | - | Network status the rule returns when it matches a health insurance plan | `"IN_NETWORK"` |
| `conditions` | Required | `object[]` | At least one condition; see Conditions | - | Conditions that must all hold (AND) for the rule to match | See Conditions |
| `name` | Optional | `string` | Non-empty | `"Rule {number}"` | Name for the rule | `"Aetna PPO - INN"` |
| `notes` | Optional | `string` \| `null` | - | `null` | Free text, returned with the decision so your app can branch on it | `"No self pay"` |
| `metadata` | Optional | `object` | Flat object of up to 20 entries; keys up to 64 characters; values `string` (up to 200 characters), `number` or `boolean` | `{}` | Your own key/value pairs, returned with the decision as `network.rules[i].metadata`. On `PATCH`, replaces the whole object | `{ "packageId": "4471", "selfPay": false }` |
| `enabled` | Optional | `boolean` | - | `true` | Whether the rule is applied | `true` |
| `startDate` | Optional | `string` \| `null` | yyyy-MM-dd | `null` | Date the rule starts applying (at start of day, UTC, inclusive) | `"2026-10-01"` |
| `endDate` | Optional | `string` \| `null` | yyyy-MM-dd, after `startDate` | `null` | Date the rule stops applying (at start of day, UTC, exclusive) | `"2027-10-01"` |

#### Conditions

- A condition is `{ key, operator, values }`.
- `values` is a non-empty array of strings, and several values amount to an inclusive OR. For example, `{ state EQUAL ["MN", "CA"] }` matches either Minnesota or California.
- All conditions of a rule must hold. When several rules match a plan, the most specific one wins.

| `key` | Type | Allowed `operator`s | Allowed `values` | Example |
| --- | --- | --- | --- | --- |
| `payerId` | enum | `EQUAL`, `NOT_EQUAL` | Verified payer IDs or payer group IDs from `GET /1-click/health/payers`. A payer group (for example Verified Blues) matches every payer in the group | `["V404110"]` |
| `payerName` | text | `EQUAL`, `NOT_EQUAL`, `INCLUDE`, `NOT_INCLUDE` | Any text. `INCLUDE` is a case-insensitive substring match | `["Aetna"]` |
| `state` | enum | `EQUAL`, `NOT_EQUAL` | Two-letter US state or territory codes (the patient's address state) | `["MA", "NY", "WA"]` |
| `insuranceTypeCodes` | enum | `INCLUDE`, `NOT_INCLUDE` | X12 EB04 insurance type codes (listed below), plus `"NONE"` meaning the eligibility response carried no code. About 7 in 10 plans carry none, so `INCLUDE ["PR", "NONE"]` reads "PPO, or unknown" | `["PR", "PS"]` |
| `planName` | text | `EQUAL`, `NOT_EQUAL`, `INCLUDE`, `NOT_INCLUDE` | Any text | `["PPO"]` |
| `relatedEntities` | text | `EQUAL`, `NOT_EQUAL`, `INCLUDE`, `NOT_INCLUDE` | Any text (names of related entities on the eligibility response, for example a PBM or TPA) | `["OPTUMRX"]` |
| `groupNumber` | text | `EQUAL`, `NOT_EQUAL`, `INCLUDE`, `NOT_INCLUDE` | Any text | `["123456-123-12345"]` |
| `groupName` | text | `EQUAL`, `NOT_EQUAL`, `INCLUDE`, `NOT_INCLUDE` | Any text | `["Pied Piper"]` |

> **No PHI in rules**
>
> Rules describe plans, not people. A text value that looks like a member ID (optional letters followed by six or more digits) or a date is rejected with the `PHI_SUSPECTED` error code. `groupNumber` is exempt from the member ID check, since group numbers legitimately look like one.

**Insurance type codes (`insuranceTypeCodes` values)**

| Code | Meaning |
| --- | --- |
| `NONE` | No insurance type code on the eligibility response |
| `12` | Medicare Secondary Working Aged Beneficiary or Spouse with Employer Group Health Plan |
| `13` | Medicare Secondary End-Stage Renal Disease Beneficiary in the Mandated Coordination Period |
| `14` | Medicare Secondary, No-fault Insurance including Auto is Primary |
| `15` | Medicare Secondary Worker's Compensation |
| `16` | Medicare Secondary Public Health Service (PHS) or Other Federal Agency |
| `41` | Medicare Secondary Black Lung |
| `42` | Medicare Secondary Veteran's Administration |
| `43` | Medicare Secondary Disabled Beneficiary Under Age 65 with Large Group Health Plan (LGHP) |
| `47` | Medicare Secondary, Other Liability Insurance is Primary |
| `AP` | Auto Insurance Policy |
| `C1` | Commercial |
| `CO` | COBRA |
| `CP` | Medicare Conditionally Primary |
| `D` | Disability |
| `DB` | Disability Benefits |
| `EP` | Exclusive Provider Organization (EPO) |
| `FF` | Family or Friends |
| `GP` | Group Policy |
| `HM` | Health Maintenance Organization (HMO) |
| `HN` | HMO - Medicare Risk (Medicare Advantage) |
| `HS` | Special Low Income Medicare Beneficiary |
| `IN` | Indemnity |
| `IP` | Individual Policy |
| `LC` | Long Term Care |
| `LD` | Long Term Policy |
| `LI` | Life Insurance |
| `LT` | Litigation |
| `MA` | Medicare Part A |
| `MB` | Medicare Part B |
| `MC` | Medicaid |
| `MH` | Medigap Part A |
| `MI` | Medigap Part B |
| `MP` | Medicare Primary |
| `OT` | Other |
| `PE` | Property Insurance - Personal |
| `PL` | Personal |
| `PP` | Personal Payment (Cash - No Insurance) |
| `PR` | Preferred Provider Organization (PPO) |
| `PS` | Point of Service (POS) |
| `QM` | Qualified Medicare Beneficiary |
| `RP` | Property Insurance - Real |
| `SP` | Supplemental Policy |
| `TF` | Tax Equity Fiscal Responsibility Act (TEFRA) |
| `WC` | Workers Compensation |
| `WU` | Wrap Up Policy |

#### Errors

| Status | `name` | When |
| --- | --- | --- |
| `400` | `BadRequest` | The body or query has the wrong shape (`message: "validation failed"`), or a rule is invalid: `message` is `"Invalid network rule"` (or `"Invalid network rules"` for a batch) and `data.errors` lists every problem, see below |
| `401` | `NotAuthenticated` | Missing or invalid API key, or a key blocked by an IP allowlist |
| `403` | `Forbidden` | 1-Click Health is not contracted or is disabled for the brand |
| `404` | `NotFound` | No rule with that `uuid` belongs to your brand |

- Each entry of `data.errors` has a stable `code`, a human-readable `message`, and (when it concerns one condition) the condition's `index` plus its `key`, `operator` and offending `value`(s).
- For a batch (an array sent to `POST`) or a `replace`, each entry also has `ruleIndex`, the position of the rule in the array you sent.
- Every problem is reported at once, so one request tells you everything to fix.

| `code` | Meaning |
| --- | --- |
| `UNKNOWN_KEY` | `key` is not one of the condition keys above |
| `OPERATOR_NOT_ALLOWED_FOR_KEY` | `operator` is not allowed for that `key` (for example `INCLUDE` on `state`) |
| `VALUE_SHAPE` | `values` is not a non-empty array of non-empty strings |
| `UNKNOWN_ENUM_VALUE` | A value is not a known payer ID, state code or insurance type code |
| `PHI_SUSPECTED` | A text value looks like a member ID or a date |
| `DUPLICATE_CONDITIONS` | Another rule of your brand (its `uuid` is in `value`), or another rule in the same request, has exactly these conditions |
| `DATE_RANGE_INVERTED` | `startDate` is not before `endDate` |
| `METADATA_INVALID` | `metadata` exceeds the limits above |

**400 Response Body Example**

```json
{
    "name": "BadRequest",
    "message": "Invalid network rule",
    "code": 400,
    "className": "bad-request",
    "data": {
        "errors": [
            {
                "code": "UNKNOWN_ENUM_VALUE",
                "index": 1,
                "key": "insuranceTypeCodes",
                "operator": "INCLUDE",
                "value": ["XX"],
                "message": "Unknown value(s) for \"insuranceTypeCodes\": XX"
            }
        ]
    }
}
```

### `GET /settings/brand/health/network-rules`

> List your brand's network rules

|  |  |
| --- | --- |
| Method | `GET` |
| Path | `/settings/brand/health/network-rules` |

#### Request

Call:

```text
GET /settings/brand/health/network-rules
```

You can optionally include query parameters, for example:

```text
GET /settings/brand/health/network-rules?status=IN_NETWORK&metadata[key]=packageId&$limit=50
```

| Parameter | Required? | Type | Format | Default | Description | Example |
| --- | --- | --- | --- | --- | --- | --- |
| `$limit` | Optional | `integer` | 1 to 100 | 10 | Number of rules per page | `50` |
| `$skip` | Optional | `integer` | - | 0 | Number of rules to skip | `50` |
| `$sort[field]` | Optional | `1` \| `-1` | `field` is `number`, `name`, `status`, `enabled`, `createdAt` or `updatedAt` | `createdAt` ascending, then `number` | Sort order | `$sort[updatedAt]=-1` |
| `uuid`, `number`, `name`, `status`, `enabled`, `createdAt`, `updatedAt` | Optional | - | Exact value, or an operator object: `$in`, `$nin`, `$ne`, `$lt`, `$lte`, `$gt`, `$gte` | - | Filter on a rule property | `status=OUT_OF_NETWORK`, `updatedAt[$gt]=1790000000000` |
| `search` | Optional | `string` | 1 to 120 characters | - | Case-insensitive substring over `name` and `notes` | `search=self%20pay` |
| `condition[key]` | Optional | `string` \| `string[]` | Condition key(s) | - | Rules that have a condition on any of these keys | `condition[key]=state` |
| `condition[payerId]`, `condition[state]`, `condition[insuranceTypeCodes]` | Optional | `string` \| `string[]` | One code or several | - | Rules whose condition on that key includes the code (exact match) | `condition[payerId]=V404110` |
| `condition[payerName]`, `condition[planName]`, `condition[relatedEntities]`, `condition[groupNumber]`, `condition[groupName]` | Optional | `object` | `{ value, operator? }` with `operator` one of `contains` (default), `equals`, `startsWith`, `endsWith` | - | Rules whose condition on that key matches the text | `condition[planName][value]=PPO` |
| `metadata[key]` | Optional | `string` \| `string[]` | Metadata key(s) | - | Rules whose `metadata` has any of these keys | `metadata[key]=packageId` |
| `metadata[value]` | Optional | `object` | `{ key, value, operator? }`, same text operators as above | - | Rules whose `metadata[key]` matches the text | `metadata[value][key]=packageId&metadata[value][value]=4471` |

All filters combine with AND.

#### Response

**GET /settings/brand/health/network-rules Response Body**

```typescript
{
    total: integer,
    limit: integer,
    skip: integer,
    data: [
        ...NetworkRule  // with number, enabled, createdAt, updatedAt
    ],
}
```

`data` holds the rules that match the query, oldest first unless sorted otherwise, each as described under Rule Object.

### `GET /settings/brand/health/network-rules/{uuid}`

> Retrieve one network rule

|  |  |
| --- | --- |
| Method | `GET` |
| Path | `/settings/brand/health/network-rules/{uuid}` |

#### Request

Call:

```text
GET /settings/brand/health/network-rules/ab280ee0-5f66-4076-9d1b-255d5f0024e3
```

#### Response

`200` with the rule as described under Rule Object, or `404` if no rule with that `uuid` belongs to your brand.

### `POST /settings/brand/health/network-rules`

> Create one network rule, or several at once

|  |  |
| --- | --- |
| Method | `POST` |
| Path | `/settings/brand/health/network-rules` |

#### Request

Send one rule body, or an array of 1 to 100 rule bodies to create several rules at once.

**POST /settings/brand/health/network-rules Request Body (one rule)**

```json
{
    "name": "Aetna PPO - INN",
    "status": "IN_NETWORK",
    "metadata": { "packageId": "4471" },
    "conditions": [
        { "key": "payerId", "operator": "EQUAL", "values": ["V404110"] },
        { "key": "insuranceTypeCodes", "operator": "INCLUDE", "values": ["PR"] }
    ]
}
```

**POST /settings/brand/health/network-rules Request Body (several rules)**

```json
[
    {
        "status": "IN_NETWORK",
        "metadata": { "packageId": "4471" },
        "conditions": [{ "key": "payerId", "operator": "EQUAL", "values": ["V404110"] }]
    },
    {
        "status": "OUT_OF_NETWORK",
        "notes": "No self pay",
        "metadata": { "packageId": "0000", "selfPay": false },
        "conditions": [{ "key": "insuranceTypeCodes", "operator": "INCLUDE", "values": ["MC"] }]
    }
]
```

A rule whose conditions exactly match another rule of your brand (regardless of order or letter case) is rejected with `DUPLICATE_CONDITIONS`, so retrying a create you are unsure about is safe.

An array is all or nothing: every rule is validated against your existing rules and against the others in the array, and if any is invalid nothing is written and each error carries its `ruleIndex`. Rules are numbered consecutively in the order sent.

#### Response

`201` with the created rule as described under Rule Object, or an array of them in the order sent.

**POST /settings/brand/health/network-rules Response Body (one rule)**

```json
{
    "uuid": "ab280ee0-5f66-4076-9d1b-255d5f0024e3",
    "number": 7,
    "name": "Aetna PPO - INN",
    "status": "IN_NETWORK",
    "notes": null,
    "metadata": { "packageId": "4471" },
    "enabled": true,
    "startDate": null,
    "endDate": null,
    "conditions": [
        { "key": "payerId", "operator": "EQUAL", "values": ["V404110"] },
        { "key": "insuranceTypeCodes", "operator": "INCLUDE", "values": ["PR"] }
    ],
    "createdAt": 1790000000000,
    "updatedAt": 1790000000000
}
```

From the next eligibility check that matches this rule, the result carries `network.status: "IN_NETWORK"` and `network.rules[0].metadata.packageId: "4471"`; see [`NetworkDecision`](https://docs.verified.inc/reference/api/types.md#networkdecision).

### `POST /settings/brand/health/network-rules/replace`

> Replace all of your brand's network rules in one call

|  |  |
| --- | --- |
| Method | `POST` |
| Path | `/settings/brand/health/network-rules/replace` |

Use this when your rules live in your own system and you push the whole list on every change, instead of diffing against ours rule by rule. Every rule you send is validated first (including duplicates within the list). Then, in a single transaction, all of your brand's existing rules are deleted and the new ones inserted, numbered from 1 in the order sent. If anything is invalid, nothing is written.

> **Warning**
>
> Rules get new `uuid`s on every replace. If your system needs to refer back to a rule, key on something you put in `metadata`, not on `uuid`.

#### Request

| Property | Required? | Type | Format | Default | Description | Example |
| --- | --- | --- | --- | --- | --- | --- |
| `rules` | Required | `object[]` | Array of rule bodies. An empty array removes all of your rules | - | The complete new set of rules | See below |
| `dryRun` | Optional | `boolean` | - | `false` | Validate and report what would happen without writing anything. Call with `true` first, check the result, then call again without it | `true` |

**POST /settings/brand/health/network-rules/replace Request Body**

```json
{
    "dryRun": true,
    "rules": [
        {
            "name": "Aetna PPO - INN",
            "status": "IN_NETWORK",
            "metadata": { "packageId": "4471" },
            "conditions": [
                { "key": "payerId", "operator": "EQUAL", "values": ["V404110"] },
                { "key": "insuranceTypeCodes", "operator": "INCLUDE", "values": ["PR"] }
            ]
        },
        {
            "name": "Medicaid - self pay",
            "status": "OUT_OF_NETWORK",
            "notes": "No self pay",
            "metadata": { "packageId": "0000", "selfPay": false },
            "conditions": [{ "key": "insuranceTypeCodes", "operator": "INCLUDE", "values": ["MC"] }]
        }
    ]
}
```

#### Response

**POST /settings/brand/health/network-rules/replace Response Body**

```typescript
{
    dryRun: boolean,  // echoes the request
    removed: integer, // rules your brand had before (all of them)
    created: integer  // rules in the new set
}
```

**POST /settings/brand/health/network-rules/replace Response Body Example**

```json
{
    "dryRun": true,
    "removed": 12,
    "created": 2
}
```

On a validation failure the response is a `400` whose `data.errors` entries each carry `ruleIndex`; see Errors.

### `PATCH /settings/brand/health/network-rules/{uuid}`

> Update a network rule

|  |  |
| --- | --- |
| Method | `PATCH` |
| Path | `/settings/brand/health/network-rules/{uuid}` |

#### Request

Send any subset of the rule body properties. The whole rule, as it would be after the update, is validated again. `metadata` and `conditions` replace the stored value rather than merging into it.

**PATCH /settings/brand/health/network-rules/{uuid} Request Body**

```json
{
    "metadata": { "packageId": "4472" },
    "enabled": false
}
```

#### Response

`200` with the updated rule as described under Rule Object (`updatedAt` changes), or `404` if no rule with that `uuid` belongs to your brand.

### `DELETE /settings/brand/health/network-rules/{uuid}`

> Delete a network rule

|  |  |
| --- | --- |
| Method | `DELETE` |
| Path | `/settings/brand/health/network-rules/{uuid}` |

#### Request

Call:

```text
DELETE /settings/brand/health/network-rules/ab280ee0-5f66-4076-9d1b-255d5f0024e3
```

#### Response

`200` with the deleted rule, or `404` if no rule with that `uuid` belongs to your brand. Rule numbers are not reused.

---

Source: https://docs.verified.inc/reference/api/endpoints
Section: Reference — https://docs.verified.inc/reference.md
Previous: Environments — https://docs.verified.inc/reference/api/environments.md
Next: Errors — https://docs.verified.inc/reference/api/errors.md
