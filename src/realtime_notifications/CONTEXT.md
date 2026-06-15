# Realtime Notifications

Realtime Notifications manages connected clients and entitlement-filtered delivery of domain events.

## Language

**Realtime Connection**:
An active websocket connection between KatApp and a client.
_Avoid_: Socket, session

**Websocket Client**:
A connected client registered to receive Realtime Notifications.
_Avoid_: Subscriber, connection record

**Websocket Event**:
A domain event transported over a Realtime Connection.
_Avoid_: Message type, notification type

**Connection ID**:
The identifier for a Realtime Connection.
_Avoid_: Socket ID, session ID

**Entitled Client**:
A Websocket Client whose Access Rights allow it to receive a Websocket Event.
_Avoid_: Authorized subscriber, permitted client

**Notification Attempt**:
An attempt to deliver a Websocket Event to one or more Websocket Clients.
_Avoid_: Send, push
