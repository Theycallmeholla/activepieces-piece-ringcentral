# RingCentral piece for Activepieces

Adds RingCentral to a self-hosted Activepieces instance.

## Actions

| Action | Endpoint |
|---|---|
| Send SMS | `POST /restapi/v1.0/account/~/extension/~/sms` |
| Post Message | `POST /team-messaging/v1/chats/{chatId}/posts` |
| Post Task | `POST /team-messaging/v1/chats/{chatId}/tasks` |
| Custom API Call | any RingCentral REST endpoint |

## Connection

OAuth2, authorization code grant. In the RingCentral Developer Console create a
**Server-side Web App** with grant type **Authorization Code**, add the redirect
URI Activepieces shows, and enable the **SMS**, **Team Messaging** and
**Read Accounts** permissions. Paste the app's Client ID and Client Secret into
the connection.

## Install

Platform admin → Pieces → install from the npm registry:

```
@theycallmeholla/activepieces-piece-ringcentral
```

## The "From" dropdown

It lists only numbers on the authenticated extension whose `features` include
`SmsSender`. RingCentral rejects any other number at send time with
`MSG-242 FeatureNotAvailable` — including numbers assigned to the extension for
caller ID only, and numbers visible at account level via
`/account/~/phone-number`, which does not return the `SmsSender` flag at all.

If the dropdown is empty, the authenticated user has no SMS-capable number.
Authorize as a user that owns one, or assign one in RingCentral admin.
