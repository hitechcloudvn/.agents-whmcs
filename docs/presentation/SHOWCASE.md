<p align="center"><img src="images/banner-en.png" alt="WHMCS DevKit Agent"></p>

# WHMCS DevKit Agent: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Markdown guides and templates that help an AI agent write WHMCS modules.

Download: [PowerPoint](agents-whmcs-en.pptx) · [PDF](agents-whmcs-en.pdf)

## What the agent gets wrong without it

| Before | With this project |
| --- | --- |
| Each module type returns results in a different shape | One table says what server, registrar and addon modules return |
| Admin forms are written without a CSRF check | CLAUDE.md requires check_token on every POST |
| Addon tables clash with WHMCS tables | Every addon table carries the mod_ prefix |

## Topics covered

<img src="images/features-en.png" alt="Provisioning modules; Payment gateways; Registrars; Addon modules; Notification providers; Security rules">

## How an agent uses the repository

<img src="images/flow-en.png" alt="Pick a type → Read the rules → Open the DevKit → Follow a workflow → Write and test">

## What is in the repository

| Part | What it does |
| --- | --- |
| CLAUDE.md | Technical rules the agent must read before writing code |
| devkits/ | 376 topic folders with module templates and configuration examples |
| skills/ | 528 development guides |
| workflows/ | 952 step-by-step procedures |
| docs/ | 556 reference pages |
| LICENSE.md, COMMERCIAL-LICENSE.md | Terms of use; commercial use needs written permission |

## Start in a few minutes

1. Clone the repository next to your module's code
2. Point the agent at CLAUDE.md
3. Ask for one module type, for example a payment gateway
4. Review the code and test it on a development WHMCS

```bash
git clone https://github.com/hitechcloudvn/.agents-whmcs.git
cd .agents-whmcs

less CLAUDE.md
less devkits/gateway-module/DEVKIT.md
less workflows/payment-gateway-module.md

# find everything about one topic
ls devkits skills workflows docs | grep vnpay
```

## Good to know

- **Non-commercial licence.** Paid work, resale and SaaS use need written permission from the owner
- **Markdown only.** Templates are code blocks to copy; nothing here is an installable module
- **Test before use.** The repository has no automated test that runs the templates against WHMCS

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](agents-whmcs-en.pdf)
