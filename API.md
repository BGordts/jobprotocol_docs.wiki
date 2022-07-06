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
        
    - `referral_link` - `string` - Personal referral link. Every candidate that applies to the role through this link will be attributed to you.
    - `referral_id` - `string` - Referral id.


Example result:
```

```



# Todo
- Explain the goal of the API
- Explain how Job Protocol works, and what the personal referral link is.