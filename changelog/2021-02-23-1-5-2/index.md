---
title: EventDispatcher 1.5.2
slug: 1-5-2
description: "Made event dispatch work while the game is paused and introduced EventIdentifier data assets."
---

Made event dispatch work while the game is paused and introduced `EventIdentifier` data assets.

Event registration now uses `EventIdentifier` objects in place of string identifiers. The new data asset provides those objects. Thanks to dean for suggesting this change.

![EventIdentifier data asset](./event-identifier-asset.png)

![EventIdentifier Blueprint example 1](./event-identifier-example-1.png)

![EventIdentifier Blueprint example 2](./event-identifier-example-2.png)
