---
title: GetSingleGamePlaytime
description: Returns a Steam user's playtime for a specified game, however only developers and publishers with a WebAPI key related to the game can retreive results.
interface: IPlayerService
method: GetSingleGamePlaytime
version: v1
http_method: GET
auth: api_key
formats: [json, xml, vdf]
privacy: developer_or_publisher
last_verified: 27 October 2026
tags:
  - IPlayerService
  - games
  - developer-dependent
  - publisher-dependent
---

# GetSingleGamePlaytime <span class="p_version">`v1`</span>

Returns information about a Steam user's playtime for a specified game.

{{ publisher_key_note() }}

{{ glance() }}

## Request

```
GET https://partner.steam-api.com/IPlayerService/GetSingleGamePlaytime/v1/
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

{{ param("appid", "uint32", "The app ID of the game to return achievements for.", required=True) }}

</div>

<div markdown>

### Example Request (Template)

=== "Readable"
    ```
    https://partner.steam-api.com/IPlayerService/GetSingleGamePlaytime/v1/?key=YOUR_PUBLISHER_API_KEY&input_json={"steamid":"STEAM_ID","appid":"APP_ID"}
    ```

=== "URL-encoded"
    ```
    https://partner.steam-api.com/IPlayerService/GetSingleGamePlaytime/v1/?key=YOUR_API_KEY&format=json&input_json=%7B%22steamid%22%3A%22STEAM_ID%22%2C%22appid%22%3A%22APP_ID%22%7D
    ```

</div>


</div>

### Response

{{ not_documented_note() }}