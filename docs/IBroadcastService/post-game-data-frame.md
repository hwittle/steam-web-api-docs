---
title: PostGameDataFrame
description: Inserts the selected game's meta data frame to a broadcast.
interface: IBroadcastService
method: PostGameDataFrame
version: v1
http_method: POST
auth: publisher_api_key
formats: [json, xml, vdf]
privacy: developer_or_publisher
last_verified: 27 December 2026
tags:
  - IBroadcastService
  - broadcast
  - meta data
  - developer-dependent
  - publisher-dependent
---

# PostGameDataFrame <span class="p_version">`v1`</span>

Inserts the selected game's meta data frame to a broadcast.

{{ publisher_key_note() }}

{{ glance() }}

## Request

```
POST https://partner.steam-api.com/IBroadcastService/PostGameDataFrame/v1/
```

{{ service_note() }}

<div class="ref-grid" markdown>

<div markdown>

### Parameters

{{ param("key", "string", "Your publisher Steam Web API key.", required=True) }}

---

{{ param("steamid", "uint64", "The 64-bit Steam ID of the account to look up.", required=True) }}

---

{{ param("appid", "uint32", "The app ID of the game to return achievements for.", required=True) }}

---

{{ param("broadcast_id", "uint64", "The broadcast ID of the Steam livestream.", required=True) }}

---

{{ param("frame_data", "string", "Game-specific payload for the metadata frame.", required=True) }}

</div>

<div markdown>

### Example Request (Template)

=== "Readable"
    ```
    https://partner.steam-api.com/IBroadcastService/PostGameDataFrame/v1/?key=YOUR_PUBLISHER_API_KEY&input_json={"steamid":"STEAM_ID","broadcast_id":"BROADCAST_ID","frame_data":"FRAME_DATA"}
    ```

=== "URL-encoded"
    ```
    https://partner.steam-api.com/IBroadcastService/PostGameDataFrame/v1/?key=YOUR_API_KEY&format=json&input_json=%7B%22steamid%22%3A%22STEAM_ID%22%2C%22broadcast_id%22%3A%22BROADCAST_ID%22%2C%22frame_data%22%3A%22FRAME_DATA%22%7D
    ```

</div>

</div>

### Response

{{ not_documented_note() }}