---
layout: page
title: "11 · FAQ"
description: Answers about terminal pairing, TV browsers, network recovery, trials and licensing.
permalink: /en/11-faq/
---

# FAQ

## The TV browser cannot open the terminal page

First check the terminal address from a phone or computer.

If other devices can open it but the TV cannot:

- Check the TV browser version.
- Check the network connection.
- Try a more compatible browser, or a computer or streaming box connected to the TV.
- Check whether a browser security policy or system setting blocks the page.

## The terminal keeps waiting for pairing

Check that the pairing information on the terminal page is still valid, then open the terminal devices page in the console and follow the prompts.

If the pairing code has expired, fetch a new one the way the current terminal page provides.

## The countdown does not match expectations

Check the system time of the server and the device, then check whether the terminal has the latest tournament state.

Try refreshing the terminal and confirm that pause, resume and level changes behave correctly.

If the problem persists, record the time, device model and steps so it can be investigated.

## What happens after the network drops?

During an outage the terminal may be unable to fetch new tournament state. After the network returns, check that it reconnects and gets the correct level, blinds and countdown.

Run a recovery test before production use.

## Is my data still there after the trial ends?

Under the current rules the club becomes read-only and existing data is not deleted just because the trial ended. The exact retention period and recovery conditions follow the current service rules.

## How many clubs can one account create?

The first club can be created directly; additional clubs require a creation invitation code issued by the platform. The console shows the actual limits.

## Why only one device and one tournament?

A new club starts with a trial allowance of one device and one tournament that counts against quota. Production quotas follow your licence.

## Can one screen be reassigned to another tournament?

In the current design a paired terminal can be reassigned in the console. Changing the tournament and re-pairing are two different operations.

## Can voice play on the main screen only?

The current design supports per-device voice switches. Check the device settings in the console and audition the voice on the target device.

## Will a custom theme affect other clubs?

In the current design a club theme belongs to its club. System themes are maintained by the platform; editing permissions follow the current version.

## Can the remote control affect another tournament?

Remote actions should be limited to the tournament bound to the terminal. Check the binding first and correct it in the console if it is wrong.

## Does the licence renew automatically?

Under the current rules the owner must actively redeem a licence code. The current terms and the console are authoritative.

[See pricing and trial details]({{ '/en/pricing/' | relative_url }})

## How do I get help?

Open the console and check the current version, licence status, terminal pairing and tournament binding.

When reporting a problem, include the device model, browser version, time, error message and repeatable steps. Never post passwords, licence codes or other credentials publicly.

For human assistance, use the WeChat or GitHub channels on the [Contact page]({{ '/en/contact/' | relative_url }}).

{% include cta.html %}
