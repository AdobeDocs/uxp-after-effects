---
id: "keyframeease"
title: KeyframeEase
description: "Represents the ease value applied to one dimension of a property's keyframe."
sidebar_label: "KeyframeEase"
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

# KeyframeEase  

## Access a KeyframeEase

An animated property's `keyInTemporalEase()` method returns an array of KeyframeEase objects. For example, with a composition as the first project item, a layer whose X Position is separated as its first layer, and a keyframe on that property:

```javascript
const app = require("aftereffects").app;
const layer = app.project.item(1).layer(1);
const position = layer.transform("X Position");
const ease = position.keyInTemporalEase(1)[0];
```

## Properties

| Name | Type | Access | Min Version | Description |
| :------ | :------ | :------ | :------ | :------ |
| influence | *number* | RW | 27.0 | The influence value of the keyframe, as shown in the Keyframe Velocity dialog box, in the range `[0.1..100.0]`. |
| speed | *number* | RW | 27.0 | The speed value of the keyframe. The units depend on the type of keyframe, and are displayed in the Keyframe Velocity dialog box. |


