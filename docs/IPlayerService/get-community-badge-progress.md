---
title: GetCommunityBadgeProgress
description: Returns a list of quests a specfied community badge needs to earn it.
interface: IPlayerService
method: GetCommunityBadgeProgress
version: v0001
http_method: GET
auth: api_key
formats: [json, xml, vdf]
privacy: public_or_owner
last_verified: 3 November 2026
tags:
  - IPlayerService
  - badge
  - privacy-dependent
---

# GetCommunityBadgeProgress <span class="p_version">`v0001`</span>

Returns a list of quests a specfied community badge needs to earn it. What comes back depends on the targeted account's privacy settings in relation to your Steam account.

{{ glance() }}

## Request

```
GET https://api.steampowered.com/IPlayerService/GetCommunityBadgeProgress/v0001/
```
{{ service_note() }}

<div class="ref-grid" markdown>

<div markdown>

### Parameters

{{ param("key", "string", "Your Steam Web API key.", required=True) }}

---

{{ param("format", "string", "Response format: `json` (default), `xml`, or `vdf`.") }}

---

{{ param("steamid", "uint64", "The 64-bit Steam ID of the account to look up.", required=True) }}

---

{{ param("badgeid", "uint32", "The badge ID of the community badge to return quests for.", required=True) }}

</div>

<div markdown>

### Example Request

#### Minimal

=== "Readable"
    ```
    https://api.steampowered.com/IPlayerService/GetCommunityBadgeProgress/v0001/?key=YOUR_API_KEY&format=json&input_json={"steamid": 76561198037297238, "badgeid": 2}
    ```

=== "URL-encoded"
    ```
    https://api.steampowered.com/IPlayerService/GetCommunityBadgeProgress/v0001/?key=YOUR_API_KEY&format=json&input_json=%7B%22steamid%22%3A%2076561198037297238%2C%20%22badgeid%22%3A%202%7D
    ```

</div>

</div>

<div class="ref-grid" markdown>

<div markdown>

### Response

The response is a single `response` object. If the account's badge details are hidden from you or the account have not made any progress, it is empty.

{{ param("quests", "Quest[]", "One object per quest, with the fields below.") }}

{{ param_bullet("questid", "uint32", "The quest's ID.") }}
{{ param_bullet("completed", "bool", "If the quest has been finished or not.") }}

</div>

<div markdown>

### Example Response

=== "JSON"
    ```json
    {
        "response": {
            "quests": [
                {
                    "questid": 115,
                    "completed": true
                },
                {
                    "questid": 128,
                    "completed": true
                },
                {
                    "questid": 134,
                    "completed": true
                },
                ...
            ]
        }
    }
    ```

=== "XML"
    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE response>
    <response>
        <quests>
            <message>
                <questid>115</questid>
                <completed>true</completed>
            </message>
            <message>
                <questid>128</questid>
                <completed>true</completed>
            </message>
            <message>
                <questid>134</questid>
                <completed>true</completed>
            </message>
            ...
        </quests>
    </response>
    ```

=== "VDF"
    ```
    "response"
    {
        "quests"
        {
            "0"
            {
                "questid"	"115"
                "completed"	"1"
            }
            "1"
            {
                "questid"	"128"
                "completed"	"1"
            }
            "2"
            {
                "questid"	"134"
                "completed"	"1"
            }
            ...
        }
    }
    ```

!!! note "Format differences"
    XML wraps each game in a `message` element, and VDF uses numbered keys with string values.

</div>

</div>