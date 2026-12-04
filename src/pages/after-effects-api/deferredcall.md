---
id: "deferredcall"
title: DeferredCall
description: "Represents an asynchronous call to a function, deferred until the current script call stack has cleared or for a specific amount of time."
sidebar_label: "DeferredCall"
repo: "uxp-aftereffects"
product: "aftereffects"
keywords:
  - Creative Cloud
  - API Documentation
  - UXP
  - Plugins
  - JavaScript
  - ExtendScript
  - SDK
  - C++
  - Scripting
  - After Effects
---

# DeferredCall  

## Access a DeferredCall

Some methods return a DeferredCall to track work that completes asynchronously. For example, with a composition as the first project item, provide a writable absolute PNG path and a time within the composition:

```javascript
const app = require("aftereffects").app;
const comp = app.project.item(1);
const pngPath = "/path/to/frame.png";
const call = comp.saveFrameToPng(0, pngPath);
```

## Properties

| Name | Type | Access | Min Version | Description |
| :------ | :------ | :------ | :------ | :------ |
| duration | *number* | R | 27.0 | The elapsed time, in seconds, that this deferred call took to complete. |


