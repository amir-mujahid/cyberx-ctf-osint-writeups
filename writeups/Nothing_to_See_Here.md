# Nothing to See Here

- **Category:** OSINT
- **Difficulty:** Easy
- **Points:** 150
- **Flag:** `cyberx{n0th1ng_1s_truly_h1dd3n}`

## Challenge

Nexora Systems took its website offline for maintenance and claims nothing interesting is left on the page. Find the flag in the provided `index.html`.

Provided file: [`index.html`](../challenge_files/Nothing_to_See_Here/index.html)

## Tools used

- Web browser: view the page and its source code

## Methodology

Read the page source, because it can contain text that the browser does not display.

## Steps

### 1. View the page

The page shows only a maintenance notice and service statuses.

![The page as a visitor sees it](../images/Nothing_to_See_Here/Nothing_to_See_Here_1_page.png)

### 2. View the page source

Right-click the page and choose "View page source". Press Ctrl+F and search for `cyberx`, the start of the flag format.

The match is in an HTML comment at lines 99-101. Comments are notes for developers and browsers do not display them.

```html
<!-- Deployment checklist: maintenance template approved.
     Temporary verification token: cyberx{n0th1ng_1s_truly_h1dd3n}
     TODO: remove temporary token before production release. -->
```

![The comment in the page source](../images/Nothing_to_See_Here/Nothing_to_See_Here_2_source.png)

## Flag

```text
cyberx{n0th1ng_1s_truly_h1dd3n}
```
