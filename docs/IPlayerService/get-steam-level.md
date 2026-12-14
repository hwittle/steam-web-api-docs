---
title: GetSteamLevel
description: Returns a Steam user's account level.
interface: IPlayerService
method: GetSteamLevel
version: v0001
http_method: GET
auth: api_key
formats: [json, xml, vdf]
privacy: public
last_verified: 13 December 2026
tags:
  - IPlayerService
  - level
  - public
---

# GetSteamLevel <span class="p_version">`v0001`</span>

Returns the level of a Steam user's account.

{{ glance() }}

## Request

```
GET https://api.steampowered.com/IPlayerService/GetSteamLevel/v0001/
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

</div>

<div markdown>

### Example Request

=== "Readable"
    ```
    https://api.steampowered.com/IPlayerService/GetSteamLevel/v0001/?key=YOUR_API_KEY&format=json&input_json={"steamid": 76561199101839601}
    ```

=== "URL-encoded"
    ```
    https://api.steampowered.com/IPlayerService/GetSteamLevel/v0001/?key=YOUR_API_KEY&format=json&input_json=%7B%22steamid%22%3A%2076561199101839601%7D
    ```

</div>

</div>

<div class="ref-grid" markdown>

<div markdown>

### Response

The response is a single `response` object.

{{ param("player_level", "uint32", "Steam user's level.") }}

</div>

<div markdown>

### Example Response

=== "JSON"
    ```json
    {
        "response": {
            "player_level": 15
        }
    }
    ```

=== "XML"
    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE response>
    <response>
        <player_level>15</player_level>
    </response>
    ```

=== "VDF"
    ```
    "response"
    {
        "player_level"	"15"
    }
    ```

</div>

</div>