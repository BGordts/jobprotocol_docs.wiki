# Set up
To get access to the Job Protocol API, please follow these steps:
1. Create an account on `https://app.jobprotocol.xyz/` by clicking `Become a Referrer`.
2. On the top right, go to `Settings`.
3. Click on `Generate new API key`.
4. Copy the API key that is displayed, you'll need it to authenticate all your API requests.

# Authentication
To authenticate your API requests, you need to set `X-API-KEY` HTTP header to your API key (see setup above).

# Endpoints
## `/roles`
Fetch all live roles. Includes personal referral link per role.

:warning: Can take a while to load, especially on your first call, as personal referral links are created for each role. Should go faster from there.

Endpoint: `https://backend.jobprotocol.xyz/roles`. Method: `GET`. Parameters: none.

Result object
- `success` - `true` | `false` - Did the request complete successfully?
- `message` - `string` - (Only when `success == false`) error message detailing the error that occured.
- `roles` - `array<object>` - (Only when `success == true`) list of live roles
    - `role` - `object` - Role information
        - `title` - `string` - Title of the role
        - `job_description` - `string` - The job description in rich text formatted with BBCode (https://en.wikipedia.org/wiki/BBCode)
        - `location` - `string` - The location(s) where the company is hiring. Can be timezones.
        - `bounty` - `number` - The Bounty for this role. This is how much the referrer of the candidate that ends up being hired earns.
        - `salary_min` - `number` - If == 0: no salary information is provided. If != 0: the low end of the salary range.
        - `salary_max` - `number`  If == 0: no salary information is provided. If != 0: the high end of the salary range.
        - `equity_pct_min` - `number`  If == 0: no equity grant information is provided. If != 0: the low end of the equity grant range (part of compensation).
        - `equity_pct_max` - `number`  If == 0: no equity grant information is provided. If != 0: the high end of the equity grant range (part of compensation).
        - `role_id` - `string` - The ID of the role.
        - `state` - `string` - Currently, always `Live`, meaning that the role is open and accepting new candidates. Hidden / closed roles are currently not returned.
        - `company` - `object` - Information of the company listing this role
            - `name` - `string` - Name of the company
            - `logo` - `string` - URL hosting the logo of the company
    - `referral_link` - `string` - Personal referral link. Every candidate that applies to the role through this link will be attributed to you.
    - `referral_id` - `string` - Referral id.


Example result:
```

```



# Todo
- Explain the goal of the API
- Explain how Job Protocol works, and what the personal referral link is.