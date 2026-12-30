# DeftWing: an AI agent for Moodle and Totara administrators

**Say what you need. DeftWing does it in Moodle or Totara.**

DeftWing™ is an AI agent inside your own Moodle™ or Totara site. Administrators, course managers and trainers ask for something in their own words, in a panel next to the page they're working on. DeftWing works out how to do it on that site, with its version, plugins and settings, carries it out, and checks the result.

It's made for training companies, companies with many employees or customers to train, and the partners who support them.

This repository holds DeftWing's public documentation. DeftWing itself is commercial software with a subscription, so its code isn't here.

- Website: [DeftWing for Moodle](https://deftwing.com/moodle/), [DeftWing for Totara](https://deftwing.com/totara/)
- See it work: book a 30-minute demo for [Moodle](https://deftwing.com/moodle/#demo) or [Totara](https://deftwing.com/totara/#demo), and bring a request of your own
- Questions: info@deftwing.com

![Moodle with DeftWing's panel on the right: DeftWing has enrolled the people who finished one course into the next one](images/moodle-enroll.png)

*A demo site. The people and courses are made up.*

## What it does

- **Carries out work in Moodle and Totara.** Set up courses, enroll people, make groups, move deadlines, create roles, change settings, import a file from HR.
- **Answers questions no report covers.** Who finished one course but isn't in the next? In Totara: whose certification expires before the next seminar event with a free seat? The answer comes from your site's own database, as text, a chart or a spreadsheet.
- **Looks for the cause when something doesn't work.** Why can't somebody see the final assessment? DeftWing looks in the settings, the database, and the code of your site and its plugins.
- **Sends reports on a schedule.** Ask once, and the answer arrives by email every week.
- **Shows people the way.** It can open the right page and point at the button, while they do the work themselves.

For administrators, DeftWing isn't limited to a list of functions that somebody made beforehand. More in [What you can ask](docs/what-you-can-ask.md).

## You stay in control

- DeftWing works within the Moodle or Totara rights of the person who asks.
- After the installation, it shows every change first and you decide. An administrator can switch that off for ordinary changes. Messages to other people, changes to rights, passwords, site settings and code, and deletions still wait for approval.
- It checks the result afterwards. Every change is listed in the conversation and logged in Moodle or Totara.
- Its scripts run in a closed-off sandbox without network access.

## The AI is included

You don't choose an AI provider, open an account or set up a key. The AI is part of the subscription, with a monthly amount of work for each plan. DeftWing runs on your own server, or your hosting company's. The AI model, Claude by Anthropic, runs outside it and reads what a request needs, which can include names and grades. Processing in the EU is available. Neither Solin nor Anthropic may use your data to train AI models.

Which data goes where, and how long it's kept: [DeftWing and your data](docs/deftwing-and-your-data.md).

## What you need

| | |
| --- | --- |
| Site | Moodle 4.5 to 5.3, or Totara 19 or 20 |
| Server | Ubuntu 22.04, 24.04 or 26.04, Debian 12, or Red Hat Enterprise Linux 9, with administrator (root) access for the installation |
| Web server | Apache |
| Database | MySQL or PostgreSQL. For Moodle also MariaDB |
| In the cloud | Amazon Web Services too, also with several web servers (on the systems above, not Amazon Linux) |

DeftWing is a Moodle or Totara plugin with a service on the same server. You install it with our instructions, or we do it for you, priced by the work your setup needs. If you run nginx or another version, [ask us](mailto:info@deftwing.com).

For IT teams and hosting providers of a Moodle site: [Setting up DeftWing for Moodle securely](docs/setting-up-deftwing-for-moodle-securely.md).

## Price

One price per site, from €249 or $269 a month, billed yearly, without tax. Everyone on the site who gets access can use it: you pay for the amount of work, not per person. All plans: [prices for Moodle](https://deftwing.com/moodle/#pricing), [prices for Totara](https://deftwing.com/totara/#pricing).

## How it compares

We compared DeftWing with other AI tools, on what they do, what you pay and what you have to arrange: [AI tools for Moodle](https://deftwing.com/moodle/ai-tools/), [AI tools for Totara](https://deftwing.com/totara/ai-tools/).

## Who makes it

DeftWing is made by [Solin](https://solin.co) in the Netherlands, Moodle and Totara specialists for over 20 years.

© Solin. You may link to and quote from this documentation. DeftWing is a trademark of Solin. Moodle is a registered trademark of Moodle Pty Ltd, and Totara is a trademark of its owner. Neither of them made or endorsed DeftWing.
