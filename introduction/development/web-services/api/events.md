---
description: API Documentation for the BugSplat Events Endpoint
---

# Events

Get a list of events, or post a new event for a given Crash ID or Crash Group (Stack Key) ID.

## Get Events

<mark style="color:blue;">`GET`</mark> `https://app.bugsplat.com/api/events`

Get all events associated with a Crash Group (Stack Key).

#### Query Parameters

| Name       | Type   | Description                                                                        |
| ---------- | ------ | ---------------------------------------------------------------------------------- |
| database   | string | Name of the database containing the specified Crash Id or Crash Group (Stack Key). |
| crashId    | number | Crash to fetch events for.                                                         |
| stackKeyId | number | Crash group to fetch events for.                                                   |

{% tabs %}
{% tab title="200: OK " %}
```json
{
  "status": "success",
  "events": [
    {
      "id": "118",
      "type": "Comment",
      "timestamp": "2022-02-02T19:25:11Z",
      "uId": "27581",
      "username": "bobby@bugsplat.com",
      "firstName": "Bobby",
      "lastName": "",
      "message": "testing 123"
    }
  ]
}
```
{% endtab %}
{% endtabs %}

### Curl Example

```bash
curl --location 'https://app.bugsplat.com/api/events?database=fred&stackKeyId=10315' \
--header 'Authorization: Bearer ••••••'
```

## Add Comment

<mark style="color:green;">`POST`</mark> `https://app.bugsplat.com/api/events/comment`

Post a new comment on a crash or on a Crash Group (Stack Key). Send either `crashId` or `stackKeyId`. If you send both, the comment goes on the crash.

An [OAuth2](../oauth2.md) client with the **restricted** scope can post comments, so a script can use this endpoint with a client credentials token.

#### Query Parameters

| Name                                      | Type   | Description                                                                           |
| ----------------------------------------- | ------ | ------------------------------------------------------------------------------------- |
| database                                  | string | Name of the database that contains the specified Crash Id or Crash Group (Stack Key). |
| crashId                                   | number | Crash to comment on                                                                   |
| message<mark style="color:red;">\*</mark> | string | Markdown string containing the body of the comment to post, up to 60,000 bytes.       |
| stackKeyId                                | number | Crash group to comment on                                                             |

{% tabs %}
{% tab title="200: OK " %}
```json
{
    "status": "success",
    "messageId": 127
}
```
{% endtab %}

{% tab title="400: Bad Request " %}
Neither `crashId` nor `stackKeyId` was sent, or `message` is empty or longer than 60,000 bytes.

```json
{
    "message": "The comment's message is empty"
}
```
{% endtab %}

{% tab title="404: Not Found " %}
The crash or crash group doesn't exist in the database.

```json
{
    "message": "Crash #123 was not found in database fred"
}
```
{% endtab %}
{% endtabs %}

### Curl Example

```bash
curl --location --request POST 'https://app.bugsplat.com/api/events/comment?database=fred&stackKeyId=10315&message=hello%20from%20**postman**!%20%F0%9F%91%8B' \
--header 'Authorization: Bearer ••••••' 
```
