<p align="center"><img src="docs/presentation/images/banner-en.png" alt="WHMCS DevKit Agent: Markdown guides and templates that help an AI agent write WHMCS modules"></p>

# WHMCS DevKit Agent

**English** · [Tiếng Việt](README.vi.md)

A knowledge base for writing WHMCS modules with an AI coding agent. `CLAUDE.md` sets the rules and function signatures; the DevKits, skills, workflows and reference pages cover provisioning modules, payment gateways, registrars, addons and notification providers. It is an independent project, not affiliated with WHMCS, under a non-commercial licence.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/agents-whmcs-en.pptx), [PDF](docs/presentation/agents-whmcs-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="Topics covered: Provisioning modules; Payment gateways; Registrars; Addon modules; Notification providers; Security rules"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Pick a type → Read the rules → Open the DevKit → Follow a workflow → Write and test"></p>

## Start from the module type

| Module | DevKit | Workflow | Skill |
|---|---|---|---|
| Provisioning | [`provisioning-module`](devkits/provisioning-module/DEVKIT.md) | [`server-provisioning-module.md`](workflows/server-provisioning-module.md) | [`whmcs-server-builder`](skills/whmcs-server-builder) |
| Payment gateway | [`gateway-module`](devkits/gateway-module/DEVKIT.md) | [`payment-gateway-module.md`](workflows/payment-gateway-module.md) | [`whmcs-gateway-builder`](skills/whmcs-gateway-builder) |
| Registrar | [`registrar-module`](devkits/registrar-module/DEVKIT.md) | [`registrar-module.md`](workflows/registrar-module.md) | [`whmcs-registrar-builder`](skills/whmcs-registrar-builder) |
| Addon | [`addon-module`](devkits/addon-module/DEVKIT.md) | [`addon-module.md`](workflows/addon-module.md) | [`whmcs-addon-builder`](skills/whmcs-addon-builder) |
| Notification | [`notification-module`](devkits/notification-module/DEVKIT.md) | [`notification-provider.md`](workflows/notification-provider.md) | [`whmcs-notification-builder`](skills/whmcs-notification-builder) |

Read [CLAUDE.md](CLAUDE.md) first: it holds the function signatures, return values, security rules and
database patterns that every module type shares. Then open the DevKit, the workflow and the skill of the row
you need.

## What is in the repository

Everything is Markdown. PHP, Smarty and SQL appear as code blocks to copy, there are no ready-made `.php` files.

| Folder | Contents |
|---|---|
| [`devkits/`](devkits) | 376 topic folders with module templates and configuration examples |
| [`skills/`](skills) | 528 development guides: 474 skill folders and 54 single files |
| [`workflows/`](workflows) | 952 step-by-step procedures |
| [`docs/`](docs) | 556 reference pages, including hooks, functions and database tables |

Topics closer to Vietnam: [`whmcs-vnpay-gateway`](devkits/whmcs-vnpay-gateway),
[`whmcs-momo-gateway`](devkits/whmcs-momo-gateway),
[`whmcs-vietnamese-payment-builder`](skills/whmcs-vietnamese-payment-builder) and
[`whmcs-einvoice-integration`](skills/whmcs-einvoice-integration).

## Return values to remember

| Module type | Success | Error |
|---|---|---|
| Server | `'success'` | an error string |
| Registrar | `['success' => true]` | `['error' => 'message']` |
| Addon | `['status' => 'success']` | `['status' => 'error']` |
| Notification | returns nothing | throws an `Exception` |

## Prompts that work with the agent

`Tạo module WHMCS` (create a module), `Bổ sung chức năng` (add a feature), `Debug module`, `Validate module`.

## Rules for the agent

1. Refer only to files inside this repository; do not mention outside directories.
2. Read `CLAUDE.md` before writing code.
3. Work from the skills, workflows, docs and DevKits.
4. Return an error string for server modules and an array for registrars; throw an exception in notification providers.

## Licence

Conditional **non-commercial** licence. Commercial use, resale, SaaS or service use, redistribution,
relicensing, marketplace publication and business exploitation are prohibited without prior written permission.
See [LICENSE.md](LICENSE.md), [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md), [NOTICE](NOTICE),
[SUPPORT.md](SUPPORT.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

**Trademark notice.** WHMCS and related WHMCS names, marks, logos and brand identifiers belong to their
respective owner(s), including WHMCS Limited or applicable rights holder(s). This project is independent and is
not affiliated with, endorsed by, sponsored by, certified by, or officially connected with WHMCS unless
separately agreed in writing. All third-party trademarks belong to their respective owners.

## Owner

| | |
|---|---|
| Legal entity | CÔNG TY CỔ PHẦN GIẢI PHÁP CÔNG NGHỆ VÀ PHẦN MỀM PHỔ TUỆ |
| English name | Pho Tue SoftWare And Technology Solutions Joint Stock Company |
| Tax code | 0318222903 |
| D-U-N-S number | 557339920 |
| Address | 128 Binh My Street, Binh My Commune, Ho Chi Minh City |

## Project documents

[License](LICENSE.md) · [Commercial licence](COMMERCIAL-LICENSE.md) · [Notices](NOTICE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md)
