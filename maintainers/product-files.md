---
title: Product files
description: Tablet, phone or foldable
group: Look it up
order: 1
icon: description
next: product-variables
---

Your makefile inherits one of these, after Android and your device. They are in `vendor/helluva/products`.

## One of these

| File | Device |
| --- | --- |
| `helluva_tablet.mk` | Tablet |
| `helluva_phone.mk` | Phone |
| `helluva_foldable.mk` | Foldable phone |

## A tablet with a modem

Add one more, after `helluva_tablet.mk`. The phone and the foldable already have both.

| File | Modem |
| --- | --- |
| `helluva_carrier.mk` | Mobile data only |
| `helluva_telephony.mk` | Calls and messages too |
