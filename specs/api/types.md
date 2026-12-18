# Types

## 1-Click Verify

### `1ClickVerificationEntity`

**1ClickVerificationEntity Type**

```typescript
{
    uuid: string,
    deviceIp?: string,
    phone?: string,
    channel: "textToSignup" | "autofill" | "silent" | "sms",
    format?: "code" | "link" | "codeAndLink" | "linkAndCode", // only relevant for the SMS channel
    status: "pending" | "sending" | "delivered" | "verified" | "expired" | "failed",
    verified: boolean,
    createdAt: integer,
    expiresAt: integer,
    deliveredAt?: integer,
    verifiedAt?: integer,
    attemptsRemaining?: integer
}
```

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `uuid` | `string` | [Version 4 UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_(random)) | Unique identifier for the `1ClickVerificationEntity` | `"535dba63-d4bd-442a-b3f6-21b785260a08"` |
| `deviceIp` | `string` | [IPv6 address](https://en.wikipedia.org/wiki/IPv6_address) | IP address of user's device (which you can get using [`GET /1-click/verifications/device-ip`](https://docs.verified.inc/reference/api/endpoints.md#get-1-click-verifications-device-ip)) | `"::121:2555:0010"` |
| `phone` | `string` | [E.164](https://www.twilio.com/docs/glossary/what-e164) | User's phone number (in [E.164](https://www.twilio.com/docs/glossary/what-e164) format) | `"+12125550010"` |
| `channel` | **`enum`** Possible values: - `"textToSignup"` - `"autofill"` - `"silent"` - `"sms"` - `"email"` Coming Soon | `camelCase` | The channel used for verification | `"textToSignup"` |
| `format` | **`enum`** Possible values: - `"code"` - `"link"` - `"codeAndLink"` - `"linkAndCode"` | `camelCase` | The format of the verification message (only relevant for the SMS channel) | `"link"` |
| `status` | **`enum`** Possible values: - `"pending"` - `"sending"` - `"delivered"` - `"verified"` - `"expired"` - `"failed"` | `camelCase` | The status of the verification | `"delivered"` |
| `verified` | `boolean` | `boolean` | Whether the phone can currently be considered verified | `true` |
| `createdAt` | `integer` | [Unix time](https://en.wikipedia.org/wiki/Unix_time) (milliseconds) | When the verification started | `1760053695000` |
| `expiresAt` | `integer` | [Unix time](https://en.wikipedia.org/wiki/Unix_time) (milliseconds) | When the verification expires (meaning it can no longer succeed) | `1760053995000` |
| `deliveredAt` | `integer` | [Unix time](https://en.wikipedia.org/wiki/Unix_time) (milliseconds) | When the verification message was delivered | `1760053699054` |
| `verifiedAt` | `integer` | [Unix time](https://en.wikipedia.org/wiki/Unix_time) (milliseconds) | When the verification succeeded | `1760053705000` |
| `attemptsRemaining` | `integer` | Any number of digits (0-9) | How many verification attempts the user has remaining | `3` |

#### Example

**1ClickVerificationEntity Example (autofill channel)**

```typescript
{
    "uuid": "535dba63-d4bd-442a-b3f6-21b785260a08",
    "deviceIp": "::121:2555:0010",
    "phone": "+12125550010",
    "channel": "autofill",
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

## 1-Click Signup

### `CredentialRequest`

**CredentialRequest Type**

```typescript
{
    type: string,
    mandatory?: "yes" | "no" | "if_available",
    children?: CredentialRequest[],
    multi?: boolean
}
```

| Property | Required? | Type | Format | Default | Description | Example |
| --- | --- | --- | --- | --- | --- | --- |
| `type` | Required | **`enum`** Most common values: - `"PhoneCredential"` - `"EmailCredential"` - `"FullNameCredential"` - `"FirstNameCredential"` - `"MiddleNameCredential"` - `"LastNameCredential"` - `"BirthDateCredential"` - `"AddressCredential"` - `"Line1Credential"` - `"Line2Credential"` - `"CityCredential"` - `"StateCredential"` - `"ZipCodeCredential"` - `"CountryCredential"` - `"SsnCredential"` | `PascalCase` | - | The type of user data a credential has | `"FirstNameCredential"` |
| `mandatory` | Optional | `enum` | `snake_case` | `"no"` | Whether the credential is required, not required, or required if available (accepted values `"yes"`, `"no"`, and `"if_available"`) | `"if_available"` |
| `children` | Optional | `CredentialRequest[]` | See [`CredentialRequest`](https://docs.verified.inc/reference/api/types.md#credentialrequest) | - | List of child `CredentialRequest`s relative to the parent `CredentialRequest` | Child `CredentialRequest`s with `type`s `"FirstNameCredential"` and `"LastNameCredential"` relative to a parent `CredentialRequest` with type `"FullNameCredential"` |
| `multi` | Optional | `boolean` | `boolean` | `false` | Whether the credential should contain multiple values if available | `true` |

#### Example

**CredentialRequest**

```typescript
{
    "type": "AddressCredential",
    "multi": true,
    "children": [
        {
            "type": "Line1Credential",
            "mandatory": "if_available"
        },
        {
            "type": "Line2Credential",
            "mandatory": "no"
        },
        {
            "type": "CityCredential",
            "mandatory": "if_available"
        },
        {
            "type": "StateCredential",
            "mandatory": "if_available"
        },
        {
            "type": "ZipCodeCredential",
            "mandatory": "if_available"
        },
        {
            "type": "CountryCredential",
            "mandatory": "if_available"
        }
    ]
}
```

---

### `1ClickEntity`

**1ClickEntity Type**

```typescript
{
    identifiers: {
        [identifierKey: string]: string
    },
    credentials: {
        [credentialKey: string]:
            string     // Single string value when `multi` is false and `children` isn't included in the credential requests
            | string[] // Array of string values when `multi` is true and `children` isn't included in the credential requests
            | Object   // Single object value when `multi` is false and `children` is included in the credential requests
            | [Object] // Array of object values when `multi` is true and `children` is included in the credential requests
    },
    metadata: {
        identifiers: {
            [identifierKey: string]: {
                [metadataKey: string]: string
            }
        },
        credentials: {
            [credentialKey: string]: {
                // Follows the same structure as `credentials` and maintains the same order for array items when `multi` is set to `true`
                [metadataKey: string]:
                    string     // Single string value when `multi` is false and `children` isn't included in the credential requests
                    | string[] // Array of string values when `multi` is true and `children` isn't included in the credential requests
                    | Object   // Single object value when `multi` is false and `children` is included in the credential requests
                    | [Object] // Array of object values when `multi` is true and `children` is included in the credential requests
            }
        }
    }
}
```

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `identifiers` | `object` | See above | User [identifiers](https://docs.verified.inc/reference/data/inputs.md#identifiers), keyed on `identifierKey` | See Example `1ClickEntity` |
| `identifierKey` | **`enum`** Possible values (see [identifiers](https://docs.verified.inc/reference/data/inputs.md#identifiers) for details): - `phone` - `email` | `camelCase` | The type of identifier | `"phone"` |
| `credentials` | `object` | See above | User [credentials](https://docs.verified.inc/reference/data/outputs.md#credentials), keyed on `credentialKey` | See Example `1ClickEntity` |
| `credentialKey` | **`enum`** Possible values (see [credentials](https://docs.verified.inc/reference/data/outputs.md#credentials) for details): - `phone` - `email` - `fullName.firstName` - `fullName.middleName` - `fullName.lastName` - `address.line1` - `address.line2` - `address.city` - `address.state` - `address.zipCode` - `address.country` - `birthDate` - `ssn` - `sex` | `camelCase` | The type of user data a credential has | `"firstName"` |
| `metadata` | `object` | See above | [Metadata](https://docs.verified.inc/reference/data/outputs.md#metadata), keyed on `metadataKey` | See Example `1ClickEntity` |
| `metadataKey` | **`enum`** Possible values: - `id` - `verificationMethod` - `status` - `issuanceDate` - `expirationDate` | `camelCase` | Any additional data that's not a user's identity data (identifiers or credentials) | `"verificationMethod"` |

The data keyed on a `credentialKey` will be one or more credential values. This data will have a type that depends on `children` and `multi` in the credential request:

- Based on `children`:

  - If the credential request has `children`, each credential value will have type `object`.

    **Example: Credential Value of Type `object`**

    If the credential request has `children`:

    **CredentialRequest with children**

    ```typescript
    {
        "type": "AddressCredential",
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
    }
    ```

    Then, the credential returned will have type `object` (and so will the corresponding metadata):

    **1ClickEntity for CredentialRequest with children**

    ```typescript
    {
        ...
        "credentials": {
            "address": {
                "line1": "5320 Newell Rd",
                "city": "Palo Alto",
                "state": "CA",
                "zipCode": "94303",
                "country": "US"
            }
        },
        "metadata": {
            ...
            "credentials": {
                "id": {
                    "address": {
                        "line1": "f5a4dc93-bc06-4bb8-bd05-17b5ba912bcd",
                        "city": "efd3820f-676a-4db1-b63e-695b66ed8ba0",
                        "state": "b65022a2-2016-41df-88f3-252e8e3a29c5",
                        "zipCode": "b747ff84-39d8-4df9-98f9-24a465f1a9ae",
                        "country": "d57a7bca-2a7c-4671-86ad-5647731cad02"
                    },
                },
                ...
            }
        }
    }
    ```
  - If the credential request does _not_ have `children`, each credential value will have type `string`.

    **Example: Credential Value of Type `string`**

    If the credential request does _not_ have children:

    **CredentialRequest without children**

    ```typescript
    {
        "type": "EmailCredential",
    }
    ```

    Then, the credential returned will have type `string` (and so will the corresponding metadata):

    **1ClickEntity for CredentialRequest without children**

    ```typescript
    {
        ...
        "credentials": {
            "email": "richard@piedpiper.net"
        },
        "metadata": {
            ...
            "credentials": {
                "id": {
                    "email": "8a1d4e35-413d-496b-b499-8810b55cfb5c"
                },
                ...
            }
        }
    }
    ```
- Based on `multi`:

  - If the credential request has `multi` set to `true`, the data keyed on `credentialKey` will be an array of credential values.

    **Example: Array of Credential Values**

    If the credential request has `multi` set to `true`:

    **CredentialRequest with multi true, with children**

    ```typescript
    {
        "type": "AddressCredential",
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
        ],
        "multi": true
    }
    ```

    **CredentialRequest with multi true, without children**

    ```typescript
    {
        "type": "EmailCredential",
        "multi": true
    }
    ```

    Then, the data returned will be an array of credential values, so it will have type `[Object]` or `string[]` (and so will the corresponding metadata):

    **1ClickEntity for CredentialRequest with multi true, with children**

    ```typescript
    {
        ...
        "credentials": {
            "address": [
                {
                    "line1": "5320 Newell Rd",
                    "city": "Palo Alto",
                    "state": "CA",
                    "zipCode": "94303",
                    "country": "US"
                },
                {
                    "line1": "9536 Meadow Dr",
                    "line2": "Apt 301",
                    "city": "San Francisco",
                    "state": "CA",
                    "zipCode": "94112",
                    "country": "US"
                },
                ...
            ],
        },
        "metadata": {
            ...
            "credentials": {
                "id": {
                    "address": [
                        {
                            "line1": "f5a4dc93-bc06-4bb8-bd05-17b5ba912bcd",
                            "city": "efd3820f-676a-4db1-b63e-695b66ed8ba0",
                            "state": "b65022a2-2016-41df-88f3-252e8e3a29c5",
                            "zipCode": "b747ff84-39d8-4df9-98f9-24a465f1a9ae",
                            "country": "d57a7bca-2a7c-4671-86ad-5647731cad02"
                        },
                        {
                            "line1": "6c7350bd-ea84-485b-baa8-fba3381cc859",
                            "line2": "5311e2c8-67a1-4fe4-8ddb-88dc8a900915",
                            "city": "c315d4ed-34c6-41a9-b7ca-c17cb4bac927",
                            "state": "e3774b5f-0996-4dc7-a9b3-8ad24c9a286c",
                            "zipCode": "abc2e42c-2864-4bf6-b262-05cb51416957",
                            "country": "fca7d486-c99b-436e-9a92-95e221e4ba5d"
                        },
                        ...
                    ],
                },
                ...
            }
        }
    }
    ```

    **1ClickEntity for CredentialRequest with multi true, without children**

    ```typescript
    {
        ...
        "credentials": {
            "email": [
                "richard@piedpiper.net",
                "richard@hooli.com",
                ...
            ],
        },
        "metadata": {
            ...
            "credentials": {
                "id": {
                    "email": [
                        "8a1d4e35-413d-496b-b499-8810b55cfb5c",
                        "b82e39cf-3bb6-4105-b9c1-bfd1ed2a4dbc",
                        ...
                    ]
                },
                ...
            }
        }
    }
    ```

    > **Arrays May Be Single Valued**
    >
    > **An array of credential values may only include one value.** If `multi` is set to `true` in a credential request, we'll return multiple values _if_ we can source them (**up to a maximum of 3**). But if we can only source a single value, we'll still return it in an array, to ensure the data type is predictable.

    > **Multi Does Not Apply to Child Credential Requests**
    >
    > **The `multi` option does not work on `children` credential requests.** It only applies to the parent credential request.
  - If the credential request has `multi` set to `false`, the data keyed on `credentialKey` will be a single credential value.

    **Example: Single Credential Value**

    If the credential request has `multi` set to `false`:

    **CredentialRequest with multi false, with children**

    ```typescript
    {
        "type": "AddressCredential",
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
        ],
        "multi": false
    }
    ```

    **CredentialRequest with multi false, without children**

    ```typescript
    {
        "type": "EmailCredential",
        "multi": false
    }
    ```

    Then, the data returned will be a single credential value, so it will have type `object` or `string` (and so will the corresponding metadata):

    **1ClickEntity for CredentialRequest with multi false, with children**

    ```typescript
    {
        ...
        "credentials": {
            "address": {
                "line1": "5320 Newell Rd",
                "city": "Palo Alto",
                "state": "CA",
                "zipCode": "94303",
                "country": "US"
            }
        },
        "metadata": {
            ...
            "credentials": {
                "id": {
                    "address": {
                        "line1": "f5a4dc93-bc06-4bb8-bd05-17b5ba912bcd",
                        "city": "efd3820f-676a-4db1-b63e-695b66ed8ba0",
                        "state": "b65022a2-2016-41df-88f3-252e8e3a29c5",
                        "zipCode": "b747ff84-39d8-4df9-98f9-24a465f1a9ae",
                        "country": "d57a7bca-2a7c-4671-86ad-5647731cad02"
                    }
                },
                ...
            }
        }
    }
    ```

    **1ClickEntity for CredentialRequest with multi false, without children**

    ```typescript
    {
        ...
        "credentials": {
            "email": "richard@piedpiper.net"
        },
        "metadata": {
            ...
            "credentials": {
                "id": {
                    "email": "8a1d4e35-413d-496b-b499-8810b55cfb5c"
                },
                ...
            }
        }
    }
    ```

#### Example

**1ClickEntity Example**

```typescript
{
    "identifiers": {
        "phone": "+12125550010"
    },
    "credentials": {
        "fullName": {
            "firstName": "Richard",
            "lastName": "Hendricks"
        },
        // Array because `multi` was set to `true` in the address credential request
        "address": [
            {
                "line1": "5320 Newell Rd",
                "city": "Palo Alto",
                "state": "CA",
                "zipCode": "94303",
                "country": "US"
            }
        ],
        "birthDate": "1989-08-01",
        "ssn": "000456789"
    },
    "metadata": {
        "identifiers": {
            "verificationMethod": {
                "phone": "otp"
            },
            "riskSignals": {
                "overall": {
                    "score": 0,
                    "level": "low",
                    "recommendation": "allow",
                    "reasonCodes": [
                        "OCR10021"
                    ]
                },
                "phone": {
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
                "email": {
                    "reasonCodes": [
                        "OCR60001",
                        "OCR60002"
                    ]
                },
                "deviceIp": {
                    "reasonCodes": [
                        "OCR50001",
                        "OCR50002"
                    ]
                }
            }
        },
        // Follows the same structure as `credentials` and maintains the same order for array items when `multi` is set to `true`
        "credentials": {
            "verificationMethod": {
                "fullName": {
                    "firstName": "phone_carrier",
                    "lastName": "phone_carrier"
                },
                // Array because `multi` was set to `true` in the address credential request
                "address": [
                    {
                        "line1": "credit_bureau",
                        "city": "credit_bureau",
                        "state": "credit_bureau",
                        "zipCode": "credit_bureau",
                        "country": "credit_bureau"
                    }
                ],
                "birthDate": "phone_carrier",
                "ssn": "phone_carrier"
            }
        }
    }
}
```

---

#### `RiskSignals`

See [Risk Signals](https://docs.verified.inc/reference/data/outputs.md#risk-signals) on the Data page for details about the attributes and when they're included.

> **Tip**
>
> You can configure which risk signals you receive using the [risk signals brand setting](https://docs.verified.inc/1-click-signup/guides/setup.md#risk-signals):
>
>
> | Option | Description |
> | --- | --- |
> | On | Include risk signals |
> | Off Not Recommended | Don't include risk signals |
>
>
> If risk signals are enabled, we will block users with an Overall Score greater than 600 and return a [`OCE017` error](https://docs.verified.inc/reference/api/errors.md#oce017).

**RiskSignals Type**

```typescript
{
    overall: {
        score: integer,
        level: "low" | "medium-low" | "medium" | "medium-high" | "high",
        recommendation: "allow" | "flag" | "block",
        reasonCodes: string[]
    },
    phone: {
        carrier: {
            id: integer,
            name: string
        }
        reasonCodes: string[]
    },
    email?: {
        reasonCodes: string[]
    },
    deviceIp?: {
        reasonCodes: string[]
    }
}
```

When enabled, the risk signals appear in identifiers metadata in a `1ClickEntity` and in some errors for [Verified error codes](https://docs.verified.inc/reference/api/errors.md#verified-error-codes), such as [`OCE017`](https://docs.verified.inc/reference/api/errors.md#oce017):

**1ClickEntity**

```typescript
{
    ...
    "metadata": {
        "identifiers": {
            "riskSignals": RiskSignals,
            ...
        },
        ...
    }
}
```

**OCE017 Error**

```typescript
{
    "name": "BadRequest",
    "message": "1-Click Blocked: Risk Score Too High",
    "code": 400,
    "className": "bad-request",
    "data": {
        "errorCode": "OCE017",
        "riskSignals": RiskSignals
    }
}
```

##### Example

**RiskSignals Example**

```typescript
{
    ...
    "metadata": {
        "identifiers": {
            ...
            "riskSignals": {
                "overall": {
                    "score": 0,
                    "level": "low",
                    "recommendation": "allow",
                    "reasonCodes": [
                        "OCR10021"
                    ]
                },
                "phone": {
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
                "email": {
                    "reasonCodes": [
                        "OCR60001",
                        "OCR60002"
                    ]
                },
                "deviceIp": {
                    "reasonCodes": [
                        "OCR50001",
                        "OCR50002"
                    ]
                }
            }
        },
        ...
    }
}
```

---

### `Error`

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

#### Example

**Error Example**

```typescript
{
    "name": "BadRequest",
    "message": "1-Click Blocked: Risk Score Too High",
    "code": 400,
    "className": "bad-request",
    "data": {
        "errorCode": "OCE017",
        "identifiers": {
            "phone": "+14045551799",
            "email": "richard@piedpiper.com"
        },
        "verificationMethod": {
            "phone": "customer_otp",
            "email": "customer_otp"
        },
        "riskSignals": {
            "overall": {
                "score": 999, // always enabled
                "level": "high", // always enabled
                "recommendation": "block", // always enabled
                "reasonCodes": [ // add on (ask Verified support to enable)
                    "OCR10032"
                ]
            },
            "phone": { // add on (ask Verified support to enable)
                "carrier": {
                    "id": 1,
                    "name": "Risky Carrier"
                }
                "reasonCodes": [
                    "OCR20009",
                    "OCR20107",
                    "OCR21012",
                    "OCR21003"
                ]
            },
            "email": { // add on (ask Verified support to enable)
                "reasonCodes": [
                    "OCR60006",
                    "OCR60006"
                ]
            }
        }
    }
}
```

---

## 1-Click Health

### `1ClickHealthEntity`

**1ClickHealthEntity Type**

```typescript
{
    healthDataUuid: string,
    externalReference?: string,
    status: "PENDING" | "PROCESSING" | "SUCCEEDED" | "FAILED" | "PARTIAL",
    results?: [
        {
            memberId: string,
            payer: Payer,
            verificationMethod?: "clearinghouse" | "self_attested",
            coverageTypes?: ("medical" | "dental" | "vision")[],
            serviceTypeCodes?: string[],
            isMedicare?: boolean,
            edi_271?: string, // included if eligibility check was run
            eligibility?: ParsedEdi271, // see ParsedEdi271 type; included if eligibility check was run
            network?: NetworkDecision // see NetworkDecision type; included if eligibility check was run and network rules are defined (in the Dashboard)
        }
    ],
    errors?: [
        {
            message: string
        }
    ]
}
```

> **Important**
>
> Eligibility info is returned only if an eligibility check was run. This happens in two cases:
>
>
> 1. **The [Check After Autofill](https://docs.verified.inc/1-click-health/guides/setup.md#check-after-autofill) brand setting is enabled:** This ensures that we automatically run an eligibility check for a user's insurance after autofilling it.
> 2. **You included member ID (and payer) as inputs:** You passed `memberId` (and `payer`) in the request body of [`POST /1-click/health`](https://docs.verified.inc/reference/api/endpoints.md#post-1-clickhealth).
>
>
> Eligibilty info consists of:
>
>
> - **The raw 271:** The `edi_271` string.
> - **A parsed version of the 271:** The `eligibility` object.

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `healthDataUuid` | `string` | [Version 4 UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_(random)) | Unique identifier for the [`1ClickHealthEntity`](https://docs.verified.inc/reference/api/types.md#1clickhealthentity) that will be returned at the end of the 1-Click Health flow | `"053cd0be-22e4-4985-84e0-d6493708ac28"` |
| `externalReference` | `string` | 1–256 characters | Your own reference string, echoed from `POST /1-click/health` request body if included | `"appointment-1042"` |
| `status` | **`enum`** Possible values: - `"PENDING"` - `"PROCESSING"` - `"SUCCEEDED"` - `"FAILED"` - `"PARTIAL"` | `UPPER_SNAKE_CASE` | Status of the 1-Click Health flow | `"PROCESSING"` |
| `results` | `object[]` | Array of `object`s | Health insurance plans. At most two are returned; when your brand has network rules, they are ordered in network, then indeterminate, then out of network | - |
| ↳ `results[i]` | `object` | Object with keys described below | Health insurance plan | - |
| ↳ ↳ `results[i].memberId` | `string` | Alphanumeric | Member ID for health insurance plan | `"V000000000"` |
| ↳ ↳ `results[i].payer` | `Payer` | See `Payer` | Payer for health insurance plan | See `Payer` Example |
| ↳ ↳ `results[i].verificationMethod` | **`enum`** Possible values: - `"clearinghouse"` - `"self_attested"` | `snake_case` | How a health insurance plan was verified | `"clearinghouse"` |
| ↳ ↳ `results[i].coverageTypes` | **`enum[]`** Possible values: - `"medical"` - `"dental"` - `"vision"` | `lower case` | Coverage type(s) of health insurance plan | `["medical"]` |
| ↳ ↳ `results[i].serviceTypeCodes` | `string[]` | Array of `string`s | List of [X12 service type codes](https://x12.org/codes/service-type-codes) for health insurance plans | `["30"]` |
| ↳ ↳ `results[i].isMedicare` | `boolean` | - | Whether health insurance plan is for Medicare | `true` |
| ↳ ↳ `results[i].edi_271` | `string` | X12 [EDI 271](https://x12.org/examples/005010x279) | Health Care Eligibility Benefit Response | See X12 [EDI 271 examples](https://x12.org/examples/005010x279) |
| ↳ ↳ `results[i].eligibility` | `ParsedEdi271` | See `ParsedEdi271` | Parsed version of `edi_271` | See `ParsedEdi271` Example |
| ↳ ↳ `results[i].network` | `NetworkDecision` | See `NetworkDecision` | Network status for health insurance plan, based on your network rules | See `NetworkDecision` Example |
| `errors` | `object[]` | Array of objects | Errors | - |
| ↳ `errors[i]` | `object` | Object with key described below | Error | `{ "message": "No coverage found" }` |
| ↳ ↳ `errors[i].message` | `string` | - | Error message | `"No coverage found"` |

#### Example

**1ClickHealthEntity Example (succeeded)**

```typescript
{
    "healthDataUuid": "9e12fe5b-5bb8-410a-ac6b-6e053e4c7e8d",
    "externalReference": "appointment-1042",
    "status": "SUCCEEDED",
    "results": [
        {
            "memberId": "A484069",
            "payer": {
                "name": "Aetna",
                "verifiedId": "V404110",
                "ids": [
                    "60054", // ids[0] is considered primary
                    "HPQRS",
                    "Z95668",
                    "10004",
                    "953402799",
                    "6400",
                    "60054MA",
                    "4500",
                    "AETNA"
                ],
                "logoUrl": "https://assets.verified.inc/1-click/health/payers/11145919-80e4-4cb0-8518-cffbf44ee9fb.png"
            },
            "verificationMethod": "clearinghouse",
            "coverageTypes": ["medical"],
            "serviceTypeCodes": ["30"],
            "isMedicare": false,
            "edi_271": ...,
            "eligibility": {
                "coverageStatus": "active",
                "coverageType": ["medical"],
                "serviceTypeCodes": ["30"],
                "payer": {
                    "name": "Aetna",
                },
                "member": {
                    "memberId": "A484069",
                    "fullName": {
                        "firstName": "Richard",
                        "lastName": "Hendricks"
                    },
                    "birthDate": "1989-08-01",
                    "sex": "Male",
                    "address": {
                        "line1": "5320 Newell Rd",
                        "line2": "",
                        "city": "Palo Alto",
                        "state": "CA",
                        "zipCode": "94303"
                    }
                },
                "plan": {
                    "name": "Managed Choice Open Access",
                    "groupNumber": "123456-123-12345",
                    "groupName": "PiedPiper",
                    "insuranceTypeCodes": ["C1"],
                    "effectiveDate": "2026-01-01",
                    "terminationDate": "2026-12-31"
                },
                "benefits": [
                    {
                        "type": "deductible",
                        "serviceTypeCodes": ["30"],
                        "insuranceTypeCode": "C1",
                        "level": "individual",
                        "network": "in",
                        "amount": "1500.00",
                        "remaining": "750.00",
                        "percent": "0.20"
                    },
                    ...
                ],
                "contacts": [
                    {
                        "name": "Aetna Member Services",
                        "serviceTypeCodes": ["30"],
                        "phone": "8005550000",
                        "fax": "8005550001",
                        "email": "memberservices@aetna.com",
                        "url": "https://aetna.com/member-services"
                    },
                    ...
                ]
            },
            "network": {
                "status": "IN_NETWORK",
                "rules": [
                    {
                        "uuid": "ab280ee0-5f66-4076-9d1b-255d5f0024e3",
                        "name": "Rule 1: Aetna | MA, NY, WA | PPO | Hooli Health | Pied Piper - INN",
                        "status": "IN_NETWORK",
                        "notes": "Requires manual review",
                        "metadata": {
                            "selfPay": false,
                            "priority": 1,
                            "packageId": "123456"
                        },
                        "startDate": "2026-10-01",
                        "endDate": "2027-10-01",
                        "conditions": [
                            {
                                "key": "payerId",
                                "operator": "EQUAL",
                                "values": ["V404110"]
                            },
                            {
                                "key": "payerName",
                                "operator": "INCLUDE",
                                "values": ["Aetna"]
                            },
                            {
                                "key": "state",
                                "operator": "EQUAL",
                                "values": ["MA", "NY", "WA"]
                            },
                            {
                                "key": "insuranceTypeCodes",
                                "operator": "INCLUDE",
                                "values": ["PR"]
                            },
                            {
                                "key": "planName",
                                "operator": "INCLUDE",
                                "values": ["PPO"]
                            },
                            {
                                "key": "relatedEntities",
                                "operator": "INCLUDE",
                                "values": ["Hooli Health"]
                            },
                            {
                                "key": "groupNumber",
                                "operator": "EQUAL",
                                "values": ["123456-123-12345"]
                            },
                            {
                                "key": "groupName",
                                "operator": "INCLUDE",
                                "values": ["Pied Piper"]
                            }
                        ]
                    }
                ]
            }
        },
        {
            "memberId": "B231615071",
            "payer": {
                "name": "UnitedHealthcare",
                "verifiedId": "V816685",
                "ids": [
                    "87726", // ids[0] is considered primary
                    "KMQTZ",
                    "77082",
                    "J87726MA",
                    "10655",
                    "2721",
                    "87726MA",
                    "95123",
                    "11077",
                    "MDC01",
                    "10192",
                    "14339",
                    "3550",
                    "3429",
                    "UHC",
                    "10806",
                    "87726E",
                    "KPIC1",
                    "8455",
                    "4523",
                    "96107",
                    "NGHPRT",
                    "6442",
                    "WCHEA",
                    "10636",
                    "10002",
                    "72126",
                    "UHCMP",
                    "6847",
                    "JDHS"
                ],
                "logoUrl": "https://assets.verified.inc/1-click/health/payers/ff5e124c-f19f-475c-9757-7fa011e5221a.png"
            },
            "verificationMethod": "clearinghouse",
            "coverageTypes": ["medical"],
            "serviceTypeCodes": ["30"],
            "isMedicare": false,
            "edi_271": ...,
            "eligibility": {
                "coverageStatus": "active",
                "coverageType": ["medical"],
                "serviceTypeCodes": ["30"],
                "payer": {
                    "name": "UnitedHealthcare",
                },
                "member": {
                    "memberId": "B231615071",
                    "fullName": {
                        "firstName": "Richard",
                        "lastName": "Hendricks"
                    },
                    "birthDate": "1989-08-01",
                    "sex": "Male",
                    "address": {
                        "line1": "5320 Newell Rd",
                        "line2": "",
                        "city": "Palo Alto",
                        "state": "CA",
                        "zipCode": "94303"
                    }
                },
                "plan": {
                    "name": "Choice Plus",
                    "groupNumber": "1234567",
                    "groupName": "PiedPiper",
                    "insuranceTypeCodes": ["C1"],
                    "effectiveDate": "2026-01-01",
                    "terminationDate": "2026-12-31"
                },
                "benefits": [
                    {
                        "type": "deductible",
                        "serviceTypeCodes": ["30"],
                        "insuranceTypeCode": "C1",
                        "level": "individual",
                        "network": "in",
                        "amount": "1500.00",
                        "remaining": "750.00",
                        "percent": "0.20"
                    },
                    ...
                ],
                "contacts": [
                    {
                        "name": "UnitedHealthcare Member Services",
                        "serviceTypeCodes": ["30"],
                        "phone": "8005550002",
                        "fax": "8005550003",
                        "email": "memberservices@uhc.com",
                        "url": "https://uhc.com/member-services"
                    },
                    ...
                ]
            },
            "network": {
                "status": "OUT_OF_NETWORK",
                "rules": [
                    {
                        "uuid": "ea703d40-a073-454e-ae3e-3931e8e2cf5a",
                        "name": "Rule 2: UnitedHealthcare | HMO | Hooli Health - OON",
                        "status": "OUT_OF_NETWORK",
                        "conditions": [
                            {
                                "key": "payerName",
                                "operator": "INCLUDE",
                                "values": ["UnitedHealthcare", "United Healthcare"]
                            },
                            {
                                "key": "insuranceTypeCodes",
                                "operator": "NOT_INCLUDE",
                                "values": ["HM"]
                            },
                            {
                                "key": "relatedEntities",
                                "operator": "INCLUDE",
                                "values": ["Hooli Health"]
                            }
                        ]
                    }
                ]
            }
        }
    ]
}
```

**1ClickHealthEntity Example (failed)**

```typescript
{
    "healthDataUuid": "df8f8623-7fee-4ee1-aeba-14e0572b132d",
    "externalReference": "appointment-2053",
    "status": "FAILED",
    "errors": [
        {
            "message": "No coverage found"
        }
    ]
}
```

---

#### `Payer`

**Payer Type**

```typescript
{
    name: string,
    verifiedId: string,
    ids: string[], // ids[0] is considered primary
    logoUrl?: string
}
```

> **Payer IDs**
>
> 1-Click Health can return many different IDs for a given payer:
>
>
> - **`verifiedId`:** This ID identifies the payer within Verified but is not used in external systems. _It never changes,_ so it can reliably used to identify the payer over time.
> - **`ids[]`:** These IDs identify the payer in external systems, like healthcare clearing houses or the payer's own system. _They may change_ over time.
>
>   - **`ids[0]`:** This is considered the primary ID for the payer and is generally the ID the payer uses for itself. _It may change_ over time.

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `name` | `string` | `Title Case` | Name of payer for health insurance plan | `"Aviato Health Insurance Of California"` |
| `verifiedId` | `string` | V followed by 6 digits (0-9) | Verified ID (never changes) of payer for health insurance plan | `"V431835"` |
| `ids` | `string[]` | Array of `string`s | IDs (can change) of payer for health insurance plan — `ids[0]` is considered primary | `["0000A"]` |
| `logoUrl` | `string` | URL | URL for logo of payer for health insurance plan | `"https://assets.verified.inc/1-click/health/payers/11145919-80e4-4cb0-8518-cffbf44ee9fb.png"` |

##### Example

**Payer Example: Aetna**

```typescript
{
    "name": "Aetna",
    "verifiedId": "V404110",
    "ids": [
        "60054", // ids[0] is considered primary
        "HPQRS",
        "Z95668",
        "10004",
        "953402799",
        "6400",
        "60054MA",
        "4500",
        "AETNA"
    ],
    "logoUrl": "https://assets.verified.inc/1-click/health/payers/11145919-80e4-4cb0-8518-cffbf44ee9fb.png"
}
```

**Payer Example: UnitedHealthcare**

```typescript
{
    "name": "UnitedHealthcare",
    "verifiedId": "V816685",
    "ids": [
        "87726", // ids[0] is considered primary
        "KMQTZ",
        "77082",
        "J87726MA",
        "10655",
        "2721",
        "87726MA",
        "95123",
        "11077",
        "MDC01",
        "10192",
        "14339",
        "3550",
        "3429",
        "UHC",
        "10806",
        "87726E",
        "KPIC1",
        "8455",
        "4523",
        "96107",
        "NGHPRT",
        "6442",
        "WCHEA",
        "10636",
        "10002",
        "72126",
        "UHCMP",
        "6847",
        "JDHS"
    ],
    "logoUrl": "https://assets.verified.inc/1-click/health/payers/ff5e124c-f19f-475c-9757-7fa011e5221a.png"
}
```

---

#### `ParsedEdi271`

**ParsedEdi271 Type**

```typescript
{
    coverageStatus?: "active" | "indeterminate" | "inactive",
    coverageTypes?: ("medical" | "dental" | "vision")[],
    serviceTypeCodes?: string[],
    payer?: {
        name: string,
    },
    member?: {
        memberId: string,
        fullName?: {
            firstName?: string,
            lastName?: string
        },
        birthDate?: string,
        sex?: string,
        address?: {
            line1?: string,
            line2?: string,
            city?: string,
            state?: string,
            zipCode?: string
        }
    },
    plan?: {
        name?: string,
        groupNumber?: string,
        groupName?: string,
        insuranceTypeCodes?: string[],
        effectiveDate?: string,
        terminationDate?: string
    },
    benefits?: {
        type?: "deductible" | "outOfPocket" | "copay" | "coinsurance" | "limitation",
        serviceTypeCodes?: string[],
        insuranceTypeCode?: string,
        level?: "individual" | "family" | string,
        network?: "in" | "out", // Directly from the 271: different from the network object of type NetworkDecision, which is based on network rules you define
        amount?: string,
        remaining?: string,
        percent?: string
    }[],
    contacts?: {
        name?: string,
        serviceTypeCodes?: string[],
        phone?: string,
        fax?: string,
        email?: string,
        url?: string
    }[]
}
```

> **Coverage Status Values**
>
> The `coverageStatus` property derives the status of a user's health insurance plan from the EDI 271:
>
>
> - **`"active"`:** The payer confirmed active coverage.
> - **`"indeterminate"`:** The payer returned no clear signal or indicated you need to contact them (EB01 `U`) to confirm. In this latter case, `contacts` contains the number(s) you need to call.
> - **`"inactive"`:** The payer confirmed inactive coverage.
>
>
> We don't _autofill_ inactive plans, but if you run an eligibility check and the plan is inactive, the response will reflect that status.

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `coverageStatus` | **`enum`** Possible values: - `"active"` - `"indeterminate"` - `"inactive"` | `camelCase` | Coverage status of health insurance plan | `"active"` |
| `coverageTypes` | **`enum[]`** Possible values: - `"medical"` - `"dental"` - `"vision"` | `lower case` | Coverage type(s) of health insurance plan | `["medical"]` |
| `serviceTypeCodes` | `string[]` | Array of `string`s | List of [X12 service type codes](https://x12.org/codes/service-type-codes) for health insurance plan | `["30"]` |
| `payer` | `object` | Object with key described below | Payer for health insurance plan | `["0000A"]` |
| ↳ `payer.name` | `string` | - | Name of payer for health insurance plan | `"Aetna"` |
| `member` | `object` | Object with keys described below | Member for health insurance plan | - |
| ↳ `member.memberId` | `string` | - | Member ID of member for health insurance plan | `"A484069"` |
| ↳ `member.fullName` | `object` | Object with keys described below | Full name of member for health insurance plan | - |
| ↳ ↳ `member.fullName.firstName` | `object` | - | First name of member for health insurance plan | `"Richard"` |
| ↳ ↳ `member.fullName.lastName` | `string` | - | Last name of member for health insurance plan | `"Hendricks"` |
| ↳ `member.birthDate` | `string` | yyyy-MM-dd | Birth date of member for health insurance plan | `"1989-08-01"` |
| ↳ `member.sex` | **`enum`** Possible values: - `"Male"` - `"Female"` | `Title Case` | Sex of member for health insurance plan | `"Male"` |
| ↳ `member.address` | `object` | Object with keys described below | Address of member for health insurance plan | `{ "line1": "5320 Newell Rd", "line2": "", "city": "Palo Alto", "state": "CA", "zipCode": "94303" }` |
| ↳ ↳ `member.address.line1` | `string` | `Title Case` | Line 1 of address of member for health insurance plan | `"5320 Newell Rd"` |
| ↳ ↳ `member.address.line2` | `string` | `Title Case` | Line 2 of address of member for health insurance plan | `""` |
| ↳ ↳ `member.address.city` | `string` | `Title Case` | City of address of member for health insurance plan | `"Palo Alto"` |
| ↳ ↳ `member.address.state` | `string` | 2 letter abbreviation (last 2 characters of [ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) code for US state/territory) | State of address of member for health insurance plan | `"CA"` |
| ↳ ↳ `member.address.zipCode` | `string` | [ZIP Code](https://en.wikipedia.org/wiki/ZIP_Code) (5 digits, 0-9) | ZIP code of address of member for health insurance plan | `"94303"` |
| `plan` | `object` | Object with keys described below | Details for health insurance plan | - |
| ↳ `plan.name` | `string` | - | Name for health insurance plan | `"Managed Choice Open Access"` |
| ↳ `plan.groupNumber` | `string` | - | Group number (for employer or purchaser group) for health insurance plan | `"123456-123-12345"` |
| ↳ `plan.groupName` | `string` | - | Group name (for employer or purchaser group) for health insurance plan | `"Pied Piper"` |
| ↳ `plan.insuranceTypeCodes` | `string[]` | Array of `string`s | List of [X12 insurance descriptor codes](https://x12.org/codes/insurance-descriptor-codes) | `["C1"]` |
| ↳ `plan.effectiveDate` | `string` | yyyy-MM-dd | Coverage start date for health insurance plan | `"2026-01-01"` |
| ↳ `plan.terminationDate` | `string` | yyyy-MM-dd | Coverage end date for health insurance plan | `"2026-12-31"` |
| `benefits` | `object[]` | Array of objects | Benefits for health insurance plan | - |
| ↳ `benefits[i].type` | **`enum`** Possible values: - `"deductible"` - `"outOfPocket"` - `"copay"` - `"coinsurance"` - `"limitation"` | `camelCase` | Type of cost share for health insurance plan | `"deductible"` |
| ↳ `benefits[i].serviceTypeCodes` | `string[]` | Array of `string`s | List of [X12 service type codes](https://x12.org/codes/service-type-codes) for health insurance plan | `["30"]` |
| ↳ `benefits[i].insuranceTypeCode` | `string` | - | [X12 insurance descriptor code](https://x12.org/codes/insurance-descriptor-codes) for health insurance plan | `"C1"` |
| ↳ `benefits[i].level` | **`enum` \| `string`** Possible values: - `"individual"` - `"family"` - `string` | `camelCase` | Coverage level that `amount` applies to for health insurance plan | `"individual"` |
| ↳ `benefits[i].network` | **`enum`** Possible values: - `"in"` - `"out"` | `camelCase` | Whether 271 says health insurance plan is in or out of network (different from the `network` object of type `NetworkDecision`, which is based on network rules you define) | `"in"` |
| ↳ `benefits[i].amount` | `string` | decimal | Dollar amount applicable (copay, or period total for deductible or out of pocket) for health insurance plan | `"1500.00"` |
| ↳ `benefits[i].remaining` | `string` | decimal | Dollar amount remaining (deductible or out of pocket) for health insurance plan | `"750.00"` |
| ↳ `benefits[i].percent` | `string` | decimal fraction | Patient coinsurance responsibility for health insurance plan | `"0.20"` |
| `contacts` | `object[]` | Array of objects | Benefits for health insurance plan | - |
| ↳ `contacts[i].name` | `string` | - | Entity to contact (e.g. the payer's member services or a carve out administrator) about health insurance plan | `"Aetna Member Services"` |
| ↳ `contacts[i].serviceTypeCodes` | `string[]` | Array of `string`s | List of [X12 service type codes](https://x12.org/codes/service-type-codes) relevant to contact for health insurance plan | `["30"]` |
| ↳ `contacts[i].phone` | `string` | - | Phone number | `"8005550000"` |
| ↳ `contacts[i].fax` | `string` | - | Fax number | `"8005550001"` |
| ↳ `contacts[i].email` | `string` | Email | Email address | `"memberservices@aetna.com"` |
| ↳ `contacts[i].url` | `string` | URL | Contact URL | `"https://aetna.com/member-services"` |

##### Example

**ParsedEdi271 Example (Aetna)**

```typescript
{
    "coverageStatus": "active",
    "coverageType": ["medical"],
    "serviceTypeCodes": ["30"],
    "payer": {
        "name": "Aetna",
    },
    "member": {
        "memberId": "A484069",
        "fullName": {
            "firstName": "Richard",
            "lastName": "Hendricks"
        },
        "birthDate": "1989-08-01",
        "sex": "Male",
        "address": {
            "line1": "5320 Newell Rd",
            "line2": "",
            "city": "Palo Alto",
            "state": "CA",
            "zipCode": "94303"
        }
    },
    "plan": {
        "name": "Managed Choice Open Access",
        "groupNumber": "123456-123-12345",
        "groupName": "PiedPiper",
        "insuranceTypeCodes": ["C1"],
        "effectiveDate": "2026-01-01",
        "terminationDate": "2026-12-31"
    },
    "benefits": [
        {
            "type": "deductible",
            "serviceTypeCodes": ["30"],
            "insuranceTypeCode": "C1",
            "level": "individual",
            "network": "in",
            "amount": "1500.00",
            "remaining": "750.00",
            "percent": "0.20"
        },
        ...
    ],
    "contacts": [
        {
            "name": "Aetna Member Services",
            "serviceTypeCodes": ["30"],
            "phone": "8005550000",
            "fax": "8005550001",
            "email": "memberservices@aetna.com",
            "url": "https://aetna.com/member-services"
        },
        ...
    ]
}
```

**ParsedEdi271 Example (UnitedHealthcare)**

```typescript
{
    "coverageStatus": "active",
    "coverageType": ["medical"],
    "serviceTypeCodes": ["30"],
    "payer": {
        "name": "UnitedHealthcare",
    },
    "member": {
        "memberId": "B231615071",
        "fullName": {
            "firstName": "Richard",
            "lastName": "Hendricks"
        },
        "birthDate": "1989-08-01",
        "sex": "Male",
        "address": {
            "line1": "5320 Newell Rd",
            "line2": "",
            "city": "Palo Alto",
            "state": "CA",
            "zipCode": "94303"
        }
    },
    "plan": {
        "name": "Choice Plus",
        "groupNumber": "1234567",
        "groupName": "PiedPiper",
        "insuranceTypeCodes": ["C1"],
        "effectiveDate": "2026-01-01",
        "terminationDate": "2026-12-31"
    },
    "benefits": [
        {
            "type": "deductible",
            "serviceTypeCodes": ["30"],
            "insuranceTypeCode": "C1",
            "level": "individual",
            "network": "in",
            "amount": "1500.00",
            "remaining": "750.00",
            "percent": "0.20"
        },
        ...
    ],
    "contacts": [
        {
            "name": "UnitedHealthcare Member Services",
            "serviceTypeCodes": ["30"],
            "phone": "8005550002",
            "fax": "8005550003",
            "email": "memberservices@uhc.com",
            "url": "https://uhc.com/member-services"
        },
        ...
    ]
}
```

---

#### `NetworkDecision`

**NetworkDecision Type**

```typescript
{
    status: string,
    rules: NetworkRule[]
}
```

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `status` | **`enum`** Possible values: - `"IN_NETWORK"` - `"OUT_OF_NETWORK"` - `"INDETERMINATE"` | `UPPER_SNAKE_CASE` | Network status of health insurance plan, based on your network rules | `"IN_NETWORK"` |
| `rules` | `NetworkRule[]` | Array of `NetworkRule`s | List of network rules that matched health insurance plan | - |
| ↳ `rules[i]` | `NetworkRule` | See `NetworkRule` | Network rule that matched health insurance plan | See `NetworkRule` Example |

##### Example

**NetworkDecision Example (in network)**

```typescript
{
    "status": "IN_NETWORK",
    "rules": [
        {
            "uuid": "ab280ee0-5f66-4076-9d1b-255d5f0024e3",
            "name": "Rule 1: Aetna | MA, NY, WA | PPO | Hooli Health | Pied Piper - INN",
            "status": "IN_NETWORK",
            "notes": "Requires manual review",
            "metadata": {
                "selfPay": false,
                "priority": 1,
                "packageId": "123456"
            },
            "startDate": "2026-10-01",
            "endDate": "2027-10-01",
            "conditions": [
                {
                    "key": "payerId",
                    "operator": "EQUAL",
                    "values": ["V404110"]
                },
                {
                    "key": "payerName",
                    "operator": "INCLUDE",
                    "values": ["Aetna"]
                },
                {
                    "key": "state",
                    "operator": "EQUAL",
                    "values": ["MA", "NY", "WA"]
                },
                {
                    "key": "insuranceTypeCodes",
                    "operator": "INCLUDE",
                    "values": ["PR"]
                },
                {
                    "key": "planName",
                    "operator": "INCLUDE",
                    "values": ["PPO"]
                },
                {
                    "key": "relatedEntities",
                    "operator": "INCLUDE",
                    "values": ["Hooli Health"]
                },
                {
                    "key": "groupNumber",
                    "operator": "EQUAL",
                    "values": ["123456-123-12345"]
                },
                {
                    "key": "groupName",
                    "operator": "INCLUDE",
                    "values": ["Pied Piper"]
                }
            ]
        }
    ]
}
```

**NetworkDecision Example (out of network)**

```typescript
{
    "status": "OUT_OF_NETWORK",
    "rules": [
        {
            "uuid": "ea703d40-a073-454e-ae3e-3931e8e2cf5a",
            "name": "Rule 2: UnitedHealthcare | HMO | Hooli Health - OON",
            "status": "OUT_OF_NETWORK",
            "conditions": [
                {
                    "key": "payerName",
                    "operator": "INCLUDE",
                    "values": ["UnitedHealthcare", "United Healthcare"]
                },
                {
                    "key": "insuranceTypeCodes",
                    "operator": "NOT_INCLUDE",
                    "values": ["HM"]
                },
                {
                    "key": "relatedEntities",
                    "operator": "INCLUDE",
                    "values": ["Hooli Health"]
                }
            ]
        }
    ]
}
```

**NetworkDecision Example (indeterminate)**

```typescript
{
    "status": "INDETERMINATE",
    "rules": [
        {
            "uuid": "ab280ee0-5f66-4076-9d1b-255d5f0024e3",
            "name": "Rule 1: Aetna | MA, NY, WA | PPO | Hooli Health | Pied Piper - INN",
            "status": "IN_NETWORK",
            "notes": "Requires manual review",
            "metadata": {
                "selfPay": false,
                "priority": 1,
                "packageId": "123456"
            },
            "startDate": "2026-10-01",
            "endDate": "2027-10-01",
            "conditions": [
                {
                    "key": "payerId",
                    "operator": "EQUAL",
                    "values": ["V404110"]
                },
                {
                    "key": "payerName",
                    "operator": "INCLUDE",
                    "values": ["Aetna"]
                },
                {
                    "key": "state",
                    "operator": "EQUAL",
                    "values": ["MA", "NY", "WA"]
                },
                {
                    "key": "insuranceTypeCodes",
                    "operator": "INCLUDE",
                    "values": ["PR"]
                },
                {
                    "key": "planName",
                    "operator": "INCLUDE",
                    "values": ["PPO"]
                },
                {
                    "key": "relatedEntities",
                    "operator": "INCLUDE",
                    "values": ["Hooli Health"]
                },
                {
                    "key": "groupNumber",
                    "operator": "EQUAL",
                    "values": ["123456-123-12345"]
                },
                {
                    "key": "groupName",
                    "operator": "INCLUDE",
                    "values": ["Pied Piper"]
                }
            ]
        },
        {
            "uuid": "ea703d40-a073-454e-ae3e-3931e8e2cf5a",
            "name": "Rule 2: UnitedHealthcare | HMO | Hooli Health - OON",
            "status": "OUT_OF_NETWORK",
            "conditions": [
                {
                    "key": "payerName",
                    "operator": "INCLUDE",
                    "values": ["UnitedHealthcare", "United Healthcare"]
                },
                {
                    "key": "insuranceTypeCodes",
                    "operator": "NOT_INCLUDE",
                    "values": ["HM"]
                },
                {
                    "key": "relatedEntities",
                    "operator": "INCLUDE",
                    "values": ["Hooli Health"]
                }
            ]
        }
    ]
}
```

---

##### `NetworkRule`

> **Info**
>
> This is the shape of a rule as it appears in a `NetworkDecision`. The [Network Rules endpoints](https://docs.verified.inc/reference/api/endpoints.md#settings-brand-health-network-rules), which let you manage rules programmatically, return the same object plus `number`, `enabled`, `createdAt` and `updatedAt`.

**NetworkRule Type**

```typescript
{
    uuid: string,
    name: string,
    status: "IN_NETWORK" | "OUT_OF_NETWORK" | "INDETERMINATE",
    notes?: string,
    metadata?: {
        [key: string]: string | number | boolean
    },
    startDate?: string,
    endDate?: string,
    conditions: {
        key: "payerId" | "payerName" | "state" | "insuranceTypeCodes" | "planName" | "relatedEntities" | "groupNumber" | "groupName",
        operator: "EQUAL" | "NOT_EQUAL" | "INCLUDE" | "NOT_INCLUDE",
        values: string[]
    }[]
}
```

| Property | Type | Format | Description | Example |
| --- | --- | --- | --- | --- |
| `uuid` | `string` | [Version 4 UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_(random)) | Unique identifier for the network rule | `"ab280ee0-5f66-4076-9d1b-255d5f0024e3"` |
| `name` | `string` | - | Name for the network rule | `"Rule 1: Aetna - INN"` |
| `status` | **`enum`** Possible values: - `"IN_NETWORK"` - `"OUT_OF_NETWORK"` - `"INDETERMINATE"` | `UPPER_SNAKE_CASE` | Network status the network rule returns | `"IN_NETWORK"` |
| `notes` | `string` | - | Notes about the network rule | `"Requires manual review"` |
| `metadata` | `object` | - | Metadata for the network rule | `{ "selfPay": false, "priority": 1, "packageId": "123456" }` |
| ↳ `metadata[key]` | `string` \| `number` \| `boolean` | Up to 200 characters (with key up to 64 characters) | Piece of metadata for the network rule | `"selfPay": false` |
| `startDate` | `string` | yyyy-MM-dd | Start date for the network rule | `"2026-10-01"` |
| `endDate` | `string` | yyyy-MM-dd | End date for the network rule | `"2027-09-30"` |
| `conditions` | `object[]` | Array of objects | Conditions for when the network rule matches | `[ { "key": "payerId", "operator": "EQUAL", "values": ["V404110"] }, { "key": "payerName", "operator": "INCLUDE", "values": ["Aetna"] }, { "key": "state", "operator": "EQUAL", "values": ["MA", "NY", "WA"] }, { "key": "insuranceTypeCodes", "operator": "INCLUDE", "values": ["PR"] }, { "key": "planName", "operator": "INCLUDE", "values": ["PPO"] }, { "key": "relatedEntities", "operator": "INCLUDE", "values": ["Hooli Health"] }, { "key": "groupNumber", "operator": "EQUAL", "values": ["123456-123-12345"] }, { "key": "groupName", "operator": "INCLUDE", "values": ["Pied Piper"] } ]` |
| ↳ `conditions[i]` | `object` | - | Condition for when the network rule matches | `{ "key": "payerId", "operator": "EQUAL", "values": ["V404110"] },` |
| ↳ ↳ `conditions[i].key` | **`enum`** Possible values: - `"payerId"` - `"payerName"` - `"state"` - `"insuranceTypeCodes"` - `"planName"` - `"relatedEntities"` - `"groupNumber"` - `"groupName"` | `camelCase` | Key for condition | `"payerId"` |
| ↳ ↳ `conditions[i].operator` | **`enum`** Possible values: - `"EQUAL"` - `"NOT_EQUAL"` - `"INCLUDE"` - `"NOT_INCLUDE"` | `UPPER_SNAKE_CASE` | Operator for condition | `"EQUAL"` |
| ↳ ↳ `conditions[i].values` | `string[]` | `camelCase` | Value(s) for condition | `["V404110"]` |

###### Example

**NetworkRule Example (all condition keys)**

```typescript
{
    "uuid": "ab280ee0-5f66-4076-9d1b-255d5f0024e3",
    "name": "Rule 1: Aetna | MA, NY, WA | PPO | Hooli Health | Pied Piper - INN",
    "status": "IN_NETWORK",
    "notes": "Requires manual review",
    "metadata": {
        "selfPay": false,
        "priority": 1,
        "packageId": "123456"
    },
    "startDate": "2026-10-01",
    "endDate": "2027-10-01",
    "conditions": [
        {
            "key": "payerId",
            "operator": "EQUAL",
            "values": ["V404110"]
        },
        {
            "key": "payerName",
            "operator": "INCLUDE",
            "values": ["Aetna"]
        },
        {
            "key": "state",
            "operator": "EQUAL",
            "values": ["MA", "NY", "WA"]
        },
        {
            "key": "insuranceTypeCodes",
            "operator": "INCLUDE",
            "values": ["PR"]
        },
        {
            "key": "planName",
            "operator": "INCLUDE",
            "values": ["PPO"]
        },
        {
            "key": "relatedEntities",
            "operator": "INCLUDE",
            "values": ["Hooli Health"]
        },
        {
            "key": "groupNumber",
            "operator": "EQUAL",
            "values": ["123456-123-12345"]
        },
        {
            "key": "groupName",
            "operator": "INCLUDE",
            "values": ["Pied Piper"]
        }
    ]
}
```

**NetworkRule Example (realistic condition keys)**

```typescript
{
    "uuid": "ea703d40-a073-454e-ae3e-3931e8e2cf5a",
    "name": "Rule 2: UnitedHealthcare | HMO | Hooli Health - OON",
    "status": "OUT_OF_NETWORK",
    "conditions": [
        {
            "key": "payerName",
            "operator": "INCLUDE",
            "values": ["UnitedHealthcare", "United Healthcare"]
        },
        {
            "key": "insuranceTypeCodes",
            "operator": "NOT_INCLUDE",
            "values": ["HM"]
        },
        {
            "key": "relatedEntities",
            "operator": "INCLUDE",
            "values": ["Hooli Health"]
        }
    ]
}
```

---

Source: https://docs.verified.inc/reference/api/types
Section: Reference — https://docs.verified.inc/reference.md
Previous: Errors — https://docs.verified.inc/reference/api/errors.md
Next: Webhooks — https://docs.verified.inc/reference/webhooks.md
