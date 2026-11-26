---
title: EventDispatcher 2.0
slug: 2-0
description: Added Gameplay Tag events, listener handles, bulk unregistration, and an asynchronous Blueprint node.
---

## Gameplay Tag events

- **Register Event** and **Invoke Event** now accept a Gameplay Tag as the event identifier.
- Send a struct payload with **Make Instanced Struct** and unpack it with **Get Instanced Struct Value**.
- Turn on **Include Child Tags** to receive events below a parent tag. A listener for `Event.UI` can also receive `Event.UI.MenuOpened`.

![Invoking a Gameplay Tag event](./gameplay-tag-events-sender.png)

![Registering a Gameplay Tag event listener](./gameplay-tag-events-listener.png)

## Listener handles

**Register Event** returns a handle. Store it to remove that individual listener with **Unregister Event By Handle** or check whether it is still active with **Is Event Handle Registered**.

![Blueprint nodes for listener handles](./listener-handles.png)

## Unregister All Events For Object

Remove an object's listeners across all event types in one call, for example during End Play or Destruct.

![Unregister All Events For Object node](./unregister-all-events-for-object.png)

## Wait For Event

This asynchronous Blueprint node resumes execution when a Gameplay Tag event arrives. Configure it to fire once or continue listening, and use **End Task** to stop it.

![Wait For Event Blueprint example](./wait-for-event.png)
