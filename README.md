<p align="center">
  <a href="https://equipworks.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/EquipWorks/.github/main/banners/church-event-registration-dark.webp">
      <img src="https://raw.githubusercontent.com/EquipWorks/.github/main/banners/church-event-registration-light.webp" width="100%" alt="Open-source church event registration, an EquipWorks project">
    </picture>
  </a>
</p>

# Open-source church event registration

<p align="center">
  <a href="https://demo.church4christ.org/en/sandbox"><b>Live demo</b></a> ·
  <a href="https://github.com/EquipWorks/church4christ">Church4Christ</a> ·
  <a href="https://github.com/EquipWorks/church4christ/blob/v1.9.5/docs/setup.md">Setup guide</a> ·
  <a href="#中文简介">中文简介</a> ·
  <a href="https://equipworks.org">EquipWorks</a>
</p>

[![Release](https://img.shields.io/badge/release-v1.9.5-317c67?labelColor=143c35)](https://github.com/EquipWorks/church4christ/releases/tag/v1.9.5)
[![License: GPL v3](https://img.shields.io/badge/license-GPL--3.0-317c67?labelColor=143c35)](LICENSE)
[![13 languages](https://img.shields.io/badge/languages-13-317c67?labelColor=143c35)](https://github.com/EquipWorks/church4christ/blob/v1.9.5/docs/i18n.md)
[![Runs on Cloudflare Workers](https://img.shields.io/badge/runs%20on-Cloudflare%20Workers-416889?labelColor=143c35)](https://workers.cloudflare.com/)

**Online sign-up for church events: your own questions, seat limits that hold, a waitlist, confirmation emails with a QR code, and a check-in desk on a phone at the door.**

This repository is the **Event Registration** edition of [Church4Christ](https://github.com/EquipWorks/church4christ), an open-source
church management system and website. It contains no separate code: the quick start below
installs Church4Christ v1.9.5 with only the Event Registration features switched on (Registration).
Everything else stays off until you turn it on.

## What you get

- **A public page for every event.** Visitors see the date, the place, and the seats left. You choose when an event appears, when sign-up opens, and when it closes.
- **The questions you need.** Build each event's form by dragging questions into order: dropdowns, yes/no, numbers, and paragraphs. Ask some once and some for each person, and show a question only when an earlier answer fits.
- **Families and groups sign up together.** One sign-up can cover several people, up to a limit you set, and they take seats together. Ticket types such as Adult and Child can each have their own limit.
- **Seat limits that hold, and a waitlist.** The last seat never goes to two people. When an event is full, people can join the waitlist and move up when seats free up.
- **Guests need no account.** A guest confirms their email with a short code before the sign-up is saved. Everyone gets a confirmation email with a QR code, a calendar file, and a private link to change or cancel.
- **A back office for each event.** Numbers at a glance, a roster you can search and filter, answer tallies, approval when you want it, sign-ups added by hand, possible duplicates, reminder emails, and one message to everyone who registered. Download the roster as a spreadsheet.
- **A check-in desk on a phone.** Volunteers find people by name or scan the QR code, and several phones stay in step. Print name badges and a sign-in sheet.
- **Access for one event only.** Give a volunteer a role on one event, such as the check-in desk, without opening the rest of the admin area. Invite the volunteer first, then give the role on the event.
- **Invite your staff.** A super administrator, such as the first administrator, can do this. The People page is not in the admin menu of this edition: open `/admin/people` on your site, or turn on People & Households in **Settings → Modules**. Add a person there and send an invitation from the profile. The person opens the link in the email, presses the button, and signs in without a password. Give rights only after that: somebody who already has rights or leads something cannot be invited.
- **13 interface languages**, including English and Chinese. Event titles, descriptions, and questions can be written in every language your site offers.

## Screenshots

![The public list of events, each marked Free](https://raw.githubusercontent.com/EquipWorks/church4christ/v1.9.5/docs/images/registration/public-list.png)

![A sign-up form for a family, with seats left and the event's own questions](https://raw.githubusercontent.com/EquipWorks/church4christ/v1.9.5/docs/images/registration/party-form.png)

![The form builder, with a question shown only when an earlier answer fits](https://raw.githubusercontent.com/EquipWorks/church4christ/v1.9.5/docs/images/registration/builder-questions.png)

![An event's back office: seats, waitlist, check-ins, answer tallies, and the roster](https://raw.githubusercontent.com/EquipWorks/church4christ/v1.9.5/docs/images/registration/backoffice-overview.png)

## Try the live demo

Open the [public sandbox](https://demo.church4christ.org/en/sandbox). Open **Register** in the site menu to see the public event list, then choose **Administrator** and open **Registration** in the admin menu. Each event has a **Check-in desk** button. All data is fictional and resets every night.

## Quick start

You need [Git](https://git-scm.com/) and [Node.js](https://nodejs.org/) 26.14.0 or newer.
These commands work in macOS and Linux terminals and in Windows PowerShell.

```bash
git clone --depth 1 --branch v1.9.5 https://github.com/EquipWorks/church4christ.git my-church
cd my-church
npm ci
npm run onboard -- --preset event-registration
```

`npm run onboard` opens a local form in your browser for your church's name, colors, logo,
and first administrator, with the Event Registration features already checked. Save the form, press
Ctrl+C in the terminal, then apply it and start the site:

```bash
node scripts/setup/index.mjs --preferences .church/preferences.json --yes --dry-run
node scripts/setup/index.mjs --preferences .church/preferences.json --yes
npm run dev
```

Prefer the terminal only? Run `npm run setup -- --mode local --preset event-registration`
instead of the form and answer the prompts.

Open the address the installer prints (usually `http://localhost:4321`). On your own
computer, `npm run dev` signs you in automatically as the first administrator, because setup
writes that email as `AUTH_DEV_BYPASS_EMAIL` in `.dev.vars`. To test the real sign-in, remove
that line, restart, and request a link: it prints to the terminal instead of being emailed.

## Good to know

- This edition runs on the default Cloudflare D1 database, where every event is free. Paid events need a Supabase (PostgreSQL) database and a Stripe account. If you plan to charge, install with Supabase from the start (`npm run setup -- --mode local --preset event-registration --backend supabase`); an existing D1 site is not moved to Supabase automatically.
- Rooms, tables, and small groups for retreats and banquets come from the separate Event Logistics feature. It is off here; turn it on later in **Settings → Modules**.
- Confirmation, reminder, and sign-in emails need an email provider when deployed. On your own computer, sign-in links print to the terminal, but guest codes and private registration links are left out there, so test guest sign-up on a deployed site. Reminders run on a schedule, only on a deployed site.

## Grow into the full system

This is the complete Church4Christ codebase with a focused starting point. When you are
ready, a super administrator, such as the first administrator, can turn on more features
(sermons, events, volunteers, groups, check-in, and more) in **Settings → Modules**, without reinstalling. Upgrades follow the
main repository's [upgrade guide](https://github.com/EquipWorks/church4christ/blob/v1.9.5/docs/upgrade.md).

## Learn more

- [Event registration](https://github.com/EquipWorks/church4christ/blob/v1.9.5/docs/features/registration.md)
- [Rooms, tables, and small groups (optional add-on)](https://github.com/EquipWorks/church4christ/blob/v1.9.5/docs/features/event-logistics.md)
- [Supabase and Stripe for paid events](https://github.com/EquipWorks/church4christ/blob/v1.9.5/docs/supabase-setup.md)
- [Putting it online with Cloudflare](https://github.com/EquipWorks/church4christ/blob/v1.9.5/docs/setup.md)

## 中文简介

### 开源教会活动报名系统

教会活动的网上报名：自订报名问题、名额上限、候补名单、附二维码的确认邮件，以及门口用手机操作的报到台。

- 每个活动都有公开页面，显示日期、地点和剩余名额；可设定何时显示、何时开放报名、何时截止。
- 拖拽排序的报名表：下拉、是/否、数字、段落；有些问题只问一次，有些每人都问，也可以按前面的回答决定是否显示。
- 一次报名可包含全家或多人，人数上限由你设定，名额一起保留；还可设定成人、儿童等票种与各自名额。
- 名额不会超卖；额满后可加入候补名单，有空位时自动递补。
- 访客无需账号，用邮箱验证码确认后报名才会保存；确认邮件附二维码、日历文件和修改/取消的私人链接。
- 每个活动的后台：数据总览、名单搜索与筛选、回答统计、按需审核、手动添加、疑似重复报名、提醒邮件、群发邮件给所有报名者，并可导出表格。
- 手机报到台：按姓名查找或扫描二维码，多部手机同步；可打印姓名牌和签到表。
- 可以只为某一个活动给同工分配角色，例如只负责报到台，不必开放其他后台功能。请先邀请同工，再分配活动的角色。
- 邀请同工：由超级管理员（例如首位管理员）操作。此版本的后台菜单里没有「会众」：请打开网站的 `/admin/people`，或在「设置 → 功能模块」里开启「会友与家庭」。在那里添加一个人，并从其档案里发送邀请。对方打开邮件里的链接并按下按钮，即可登录，无需密码。请在对方确认之后再给予权限：已有权限或已担任负责人的人无法被邀请。
- 支持 13 种界面语言（含中英文）；活动标题、说明和问题可以用网站开放的每种语言填写。

#### 使用前请了解

- 此版本使用默认的 Cloudflare D1 数据库，所有活动都是免费的。付费活动需要 Supabase（PostgreSQL）数据库和 Stripe 账户。如果打算收费，请从一开始就用 Supabase 安装（`npm run setup -- --mode local --preset event-registration --backend supabase`）；已有的 D1 网站不会自动转到 Supabase。
- 退修会和宴会的房间、桌次和分组属于另外的「活动后勤」功能。此版本预设关闭，以后可以在「设置 → 功能模块」里开启。
- 网站部署后，确认、提醒和登录邮件都需要邮件服务商。在自己的电脑上，登录链接会显示在终端里，但访客验证码和报名的私人链接不会显示，请在已部署的网站上测试访客报名。提醒邮件按时间表发送，只有已部署的网站才会寄出。

本仓库是 [Church4Christ](https://github.com/EquipWorks/church4christ) 的单一功能版本，不包含另外的代码。按上面的快速开始安装后，
得到的是完整的 Church4Christ v1.9.5，只预先开启了这一组功能；以后超级管理员（例如首位管理员）可以在「设置 → 功能模块」里开启更多功能。

在自己的电脑上运行 `npm run dev` 时，网站会自动以首位管理员的身份登录，因为安装程序已把该邮箱写入 `.dev.vars` 的 `AUTH_DEV_BYPASS_EMAIL`。
要测试真正的登录，请删除这一行、重新启动并申请登录链接；链接会显示在终端里，不会寄出邮件。

Church4Christ 是 [EquipWorks](https://equipworks.org/cn) 的项目。EquipWorks 是一个以 AI 为原生开发方式的基督教技术事工，目前仍处于组织筹建阶段。

## Contributing

All the code lives in the main repository. Please open [issues and questions](https://github.com/EquipWorks/church4christ/issues)
there, and read its [contributing guide](https://github.com/EquipWorks/church4christ/blob/main/CONTRIBUTING.md) before you send a
pull request.

## Security

Please report a security problem privately, through
[GitHub's private report form](https://github.com/EquipWorks/church4christ/security/advisories/new), not in a public issue.

## License

[GNU GPL v3](LICENSE), the same license as Church4Christ.

## About EquipWorks

Church4Christ and its editions are a project of [EquipWorks](https://equipworks.org), an
AI-native Christian technology ministry that equips churches, Christian ministries, and
individuals with free and open-source technology to serve God’s Kingdom. EquipWorks is in its
organizational formation stage.

[All projects](https://equipworks.org/portfolio) · [How we work](https://equipworks.org/how-we-work) · [Get involved](https://equipworks.org/get-involved)
