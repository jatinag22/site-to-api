# 0067 Headful captures present as a normal Chrome

Status: Accepted (2026-12-17). Supersedes the automation-flag part of 0008.

## Context
0008 had capture present as automated Chrome: Playwright's `--enable-automation` switch stayed
on, so every page saw `navigator.webdriver === true`. In a capture a person drives the browser by
hand, or a capture script repeats what that person does, on their own account. The flag told sites
the person was a bot, and portals that check it (the Income Tax portal's AIS flow) treated a real
user's session as automated.

Dropping `--enable-automation` alone is not enough: measured with Chrome 159 on macOS,
`navigator.webdriver` stays `true` because of the debugging connection Playwright drives the
browser over. `--disable-blink-features=AutomationControlled` turns that off.

## Decision
- A headful capture (by hand or with `--script`, minimized or not) launches Chrome without
  `--enable-automation` and with `--disable-blink-features=AutomationControlled`. Pages see
  `navigator.webdriver === false`, as in the person's own Chrome.
- A headless capture keeps Playwright's defaults: a windowless browser is not a person's browser.
- Nothing else changes from 0008: no stealth plugins, no fingerprint patching (user agent,
  plugins, WebGL), no solving, replaying or generating bot-protection challenges or sensor data.
  Bot-protection steps are still recorded as browser-only.

## Consequences
- Verified with the built CLI on macOS: a hand-driven and a scripted capture both reported
  `navigator.webdriver=false`; a headless one is unchanged. Chrome's window shows no extra bar
  (Playwright starts Chrome with `--disable-infobars`).
- A site that blocks a browser for other reasons still blocks it; the step stays browser-only.
