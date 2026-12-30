# Setting up DeftWing for Moodle securely

For the IT team or hosting provider of a Moodle™ site

DeftWing™ is an AI agent in a sidebar of your Moodle site, made by Solin in the Netherlands, Moodle and Totara specialists for over 20 years. People ask for something in plain language, and DeftWing looks it up or carries it out in Moodle. For a site administrator it can do almost anything that administrator could do, so it deserves the same care as an administrator account.

This document describes what is installed on your server, what DeftWing can reach, which limits are built in, which risks remain, and what we ask you to set up. It covers a site with one web server that you or your hosting provider runs. For a site with several web servers, we describe the setup with you separately.

It is not the installation manual. You receive a separate installation guide with the software, which gives every step and command in order. In this document, `<site>` stands for the short name of your site, which we agree with you before the installation.

## 1. What runs where

| Part | Where | What it does |
| --- | --- | --- |
| The Moodle plugin | In Moodle, like any other plugin | Shows the sidebar, holds the settings, and decides who may use DeftWing |
| The DeftWing service | On the Moodle server, under a separate account that nobody can log in with | Carries out the work and calls the AI model |
| The AI model | At the AI provider, under Solin's account | Understands the request and plans the work, step by step |

The DeftWing service on your server opens an encrypted connection (HTTPS) to the AI provider, sends the request and the data DeftWing looks up for it, and receives the answer over that same connection. The answer can ask the service to look something up or make a change, and the service carries that out within the limits in section 4. The AI provider does not open connections to your server, so no incoming access has to be allowed for it.

The AI model is Claude, made by Anthropic. It runs at one of two providers, and we agree with you beforehand which one your site uses:

- **Amazon Web Services,** which processes the requests within the European Union.
- **Anthropic itself,** which does not guarantee processing within the European Union.

Web search is separate. It always goes to Anthropic and is processed outside the European Union, also when your site uses Amazon. It is on after the installation, and you can switch it off (section 5).

Solin provides the AI account, so you don't need one. We issue a credentials file for your site, which works like a license: it holds your subscription and gives your site access to the AI. A site administrator uploads it in Moodle, and DeftWing stores its contents encrypted. Section 6 explains how this file differs from the keys on your server. The data processing agreement with Solin describes what happens to the data at Solin and at the provider, and how long it is kept.

## 2. What the server needs

| | Needed |
| ------ | ------------------ |
| Site | Moodle 4.5 to 5.3, with a fixed site address over HTTPS |
| Operating system | Ubuntu 26.04, 24.04 or 22.04, Debian 12, or Red Hat Enterprise Linux 9 (also AlmaLinux 9 and Rocky Linux 9), on a 64-bit Intel or AMD processor |
| PHP | A version your Moodle supports. Ubuntu 26.04 comes with PHP 8.5, which Moodle 4.5 refuses. On that system, a Moodle 4.5 site needs PHP 8.3 or older from another package source |
| Web server | Apache |
| Database | MySQL, MariaDB or PostgreSQL, in a version your Moodle version supports. On the same server, or on another one over an encrypted connection |
| Command-line programs | PHP's command line with the extensions your site uses, and the command-line client of your database |
| Memory and processor | Allow at least 4 GB of memory and two processor cores for DeftWing, on top of what Moodle uses. On a busy site, allow 8 GB: up to four requests can run at the same time, and each script can use up to 1 GB |
| Disk | Allow 10 GB of local disk, of which 5 GB is reserved for temporary files. On Ubuntu 22.04, allow 25 GB |
| Network | Direct outgoing HTTPS (port 443). A server that reaches the internet only through a proxy cannot run DeftWing |
| Moodle's scheduled tasks | Cron runs at least every 15 minutes, preferably every minute |
| When the installer runs | Root access and the database administrator's login, each time (section 7) |
| Only on Ubuntu 22.04 | Moodle's data folder must have mode 2777 (writable for every account), inside a folder that other accounts cannot enter. If your policy does not allow this, use one of the other systems |

We recommend a server, or virtual machine, for this one Moodle site only, so that a problem in one site cannot spread to another. Before the installation we go through your site's configuration with you. The installer checks it as well, and stops with an explanation when it finds a setting DeftWing cannot work with, such as Moodle caches in Memcached.

### What the installer changes on the server

DeftWing's service comes as a package for your Linux system. Its installer runs as root; the service itself does not.

- **Software:** the package needs podman and bubblewrap, which keep scripts and the AI program apart from the rest of the server, nftables (a firewall) and some smaller packages. Your system's package manager fetches these from its own repositories. The installer itself downloads nothing.
- **System account:** `deftwing`, without a login. The service runs under it as `deftwing@<site>`. The account is a member of the web server's group, because DeftWing reads and writes files in Moodle's data folder.
- **System services:** systemd units for the service, its firewall and its disk space for temporary files, and timers that check the key file (section 6) and keep the firewall's addresses up to date.
- **Security profiles:** an AppArmor profile for bubblewrap on Ubuntu 24.04, or an SELinux module with labels for DeftWing's folders and port on Red Hat systems.
- **Database:** three accounts of DeftWing's own, and triggers that protect Moodle's standard log and the history of its settings. The installer creates these accounts itself, with their passwords and rights, so you don't have to prepare them. If PostgreSQL runs on the same server, the installer also adds a block to `pg_hba.conf`, keeps a copy of the old file and reloads PostgreSQL. For PostgreSQL on another server we give you the lines to add.
- **Apache:** one configuration file for the path `/deftwing-svc/`, included in your site's configuration. On Ubuntu and Debian the modules `proxy` and `proxy_http` are switched on. Apache is reloaded, not restarted, and only when its own configuration test passes.
- **Firewall:** a separate nftables table that applies only to the `deftwing` account. The installer leaves your own rules as they are.
- **Folders:** its program in `/opt/deftwing-agent`, its settings and keys in `/etc/deftwing`, its working files in folders under `/var/lib` that start with `deftwing`, a `deftwing` folder in Moodle's data folder, and another in Moodle's `secret` folder. Section 6 lists the files you must not delete.

These are the main changes. The installation guide and the package describe the smaller ones for each system.

### Stopping and removing DeftWing

As root, `systemctl disable --now deftwing@<site>` stops the service and keeps it off after a restart of the server. Moodle carries on as usual, and people who open the sidebar read that DeftWing cannot be reached. Keep in mind:

- A script that is already running can go on for about two more minutes, and may finish the change it is making.
- Changes that were already made stay.
- Running the installer or updating the package switches the service on again, so hold back package updates for as long as it has to stay off.
- A scheduled request that came due in the meantime may still run after DeftWing is switched on again.

To remove DeftWing, work in this order:

1. If you use the helpdesk add-on, disconnect it in DeftWing's settings while the service still runs, so that its access to the helpdesk ends. If this site is a copy and the original is still in use, skip the disconnecting: the sign-ins belong to the original. Then stop the service with the command above.
2. Uninstall the plugin in Moodle, and delete its folder from Moodle's code: `local/deftwing`, or `public/local/deftwing` from Moodle 5.1. If the folder stays, Moodle installs the plugin again. When the folder is gone on every web server, run Moodle's upgrade once (`admin/cli/upgrade.php`) as the web server's user. Until then, Moodle's scheduled tasks and outgoing mail stand still.
3. Remove the line in Apache's configuration that includes DeftWing's file, then that file, and reload Apache. In the other order, Apache doesn't start.
4. Remove DeftWing's triggers and its three accounts from the database, and on PostgreSQL also its functions and its block in `pg_hba.conf`. We send you the commands for your database. Do this before the next step.
5. Remove the package with `apt purge deftwing-agent` or `dnf remove deftwing-agent`.
6. First make sure you have a copy of the key file (section 6), and keep it for as long as you may want to restore a backup with DeftWing. Then remove what is left, in this order: DeftWing's remaining services, its disk space for temporary files and its firewall table; the folders listed above; and the `deftwing` account. We send you the commands.

## 3. What goes over the network

No new port has to be opened to the internet. The sidebar uses your site's own address, on the path `/deftwing-svc/`, and Apache passes those requests to the service on the same server.

Outgoing, the service uses name lookups (DNS), your database and your site's own address. It also makes these connections, all over HTTPS:

| To | What is sent |
| ------- | ----------------- |
| The AI provider | The request, and the data DeftWing looks up for it. This can include personal data, such as names and grades. The AI decides what to look up, so it can be more than strictly needed |
| Solin, once a day and shortly after the service starts | DeftWing's version, the number and cost of the previous day's AI requests, notices about the monthly usage, and any request for extra usage or another plan. It contains no conversation content and no personal data. While a request for extra usage or another plan waits for an answer, DeftWing contacts Solin every 15 minutes. Solin can send back a renewed credentials file. An outage at Solin does not stop DeftWing |
| Anthropic's web search, when a task needs a public web page | The search terms only. DeftWing refuses a search with an email address, a phone number that starts with + or 0, or the full name of someone on your site. It does not catch everything, such as a first name alone or a misspelled name |
| Public web pages | An ordinary request for a page or picture that someone named, that a search found, or that an earlier page linked to, and for any address these redirect to. A scheduled request can also open an address in its own text (section 8) |
| Your helpdesk system, only with the optional helpdesk add-on | Requests for the tickets your support team works on, and the replies and notes they send from DeftWing. The text of a ticket that someone hands to DeftWing also goes to the AI provider, with email addresses masked and without attachments or internal comments |

Moodle itself also sends mail for DeftWing: a request for extra usage or another plan goes to the company that sold you the subscription, which is Solin or a partner of Solin. A partner also gets notices about the monthly usage.

DeftWing's firewall keeps the service out of your private network, except for your site, your database and your name servers. It does not limit which public addresses the service can reach over HTTPS, because a web page can be anywhere. Section 8 describes the risk that remains.

People can also schedule a request, such as a weekly report. Scheduled requests can only read. Moodle mails the result to the person who scheduled it, and to other users of the site that person named. DeftWing can also email an answer or a file to other users once. These emails can contain personal data. An email to other people always waits for approval, and for a scheduled request one approval covers all later runs. If you switch off "Send results as attachments" in DeftWing's settings, people get only a link to their own results, and DeftWing emails nobody else. Another setting stops people from scheduling new requests; requests that are already scheduled keep running until they are paused or deleted.

People can dictate a request instead of typing it. That uses the speech recognition in their browser, and some browsers send the audio to their maker, for example Chrome to Google. A Moodle setting switches dictation off.

## 4. Limits that are built in

An AI model can make mistakes, and text it reads (a forum post, an uploaded file, a web page) can contain instructions meant to mislead it. This is called prompt injection. The best AI models now resist most attempts. The security company Gray Swan made a test for it, together with the British and American government institutes for AI safety and with AI developers. In the results Anthropic published in September 2026, a single attempt succeeded less than 1 percent of the time against each of the Claude models shown.

No AI model is immune, though, and an attacker who keeps trying has a better chance. In a tougher test on programming tasks, with 200 attempts per task, an automated attacker got through at least once in many of the tasks. These results are about the AI models, not about DeftWing.

The UK's National Cyber Security Centre warns that prompt injection may never be fully prevented, and advises limits that do not depend on the AI. DeftWing is built that way: the limits below are enforced by the operating system, the database, Moodle and the DeftWing service, and not by instructions to the AI. They reduce the damage a mistake can do. Section 8 says what they do not stop.

Sources: Anthropic's model report of September 28, 2026, section 5.2, listed at https://www.anthropic.com/system-cards; the research behind the test, https://arxiv.org/abs/2603.15714; the National Cyber Security Centre, https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection.

- **Rights.** Site administrators can use DeftWing only if you select them by name. Other roles can use it only if you switch on their access to DeftWing, with the setting "Let other roles use DeftWing". They then work within their own Moodle permissions. That setting gives access to managers and course creators, unless you choose other roles. For site administrators, DeftWing can also write and run scripts, which can read every table of the Moodle database except DeftWing's own.
- **Moodle's code.** The service and its scripts cannot change it directly. Two indirect routes remain: Moodle's own page for installing plugins, and a script that arranges for something to run later as the web server's user (section 8). When the web server cannot write to the code folder (section 5), neither route can change Moodle's code.
- **Scripts.** Each script runs in a new container, which is removed afterwards. It has limits on time, memory and processor use, and no network. It reaches the database only through the DeftWing service.
- **Database.** Scripts never use Moodle's own database account. DeftWing has three accounts of its own. Scripts that look something up use the first, and cannot save any change. Scripts that make a change use the second, which cannot alter the database's structure. The third is for DeftWing's own tables only.
- **Records.** Each script that makes a change is recorded in Moodle's log and in the server's system log. Scripts cannot change or delete entries in Moodle's standard log or in the history of its settings, as long as you run the installer again when section 7 asks for it. They can change other history, such as the grade history.
- **Passwords and keys.** The AI and its scripts cannot directly read Moodle's configuration file, Moodle's own database password, or the keys that protect DeftWing's stored credentials. A script does hold the password of the restricted account it runs under. That password works only for the database. With the database on the same server, it works only from that server. With the database on another server, it works only from the Moodle server's network. A script that makes changes can also open settings that Moodle stores encrypted. Section 8 describes an indirect route to what the web server's user can read.

### Which changes wait for approval

After the installation, the Moodle setting "Ask for approval before changes" is on: DeftWing shows every change on a card in the sidebar, and carries it out only after the person who asked for it approves it. Looking something up never asks.

A site administrator can switch the setting off. DeftWing then carries out ordinary changes at once, also with a script: courses, activities, dates and grades, but also creating or suspending accounts, enrolling participants, and groups. These changes still wait, whatever the setting:

- something will be lost: deleting, unenrolling someone, emptying a course, clearing a text, or overwriting recorded grades or completion. DeftWing then shows a warning
- roles and permissions, including enrolling someone with more rights than a participant, and moving a course category
- passwords and access tokens of existing accounts
- settings of the whole site
- code on the site, such as JavaScript in a text or an HTML file
- messages, posts and emails to other people

**With approvals off, DeftWing may make a change nobody asked for.** It reads what people write on your site, such as forum posts and submitted work, and a hidden instruction in such a text can mislead any AI. DeftWing recognizes the usual ways of making the changes in this list, not every possible way. A script can also clear a text, or give a grade through Moodle's own grading functions where one was already recorded, without a warning. There is no general undo button: to reverse a change, you may need the old values or a backup.

Conversations are kept in your own Moodle database, with working files on the server, and deleted 30 days after they were last used. To change that period, set `DEFTWING_RETENTION_DAYS` in `/etc/deftwing/<site>/agent.env` and restart the service.

## 5. What we ask you to set up

### For whoever manages Moodle

**Choose carefully who may use DeftWing.** This is the most important measure. Select only site administrators you would trust with the whole site and its server. For other roles, choose people you trust to use an AI agent that can do what their own permissions allow.

**Protect those accounts.** Switch on multi-factor authentication for everyone who may use DeftWing and for all site administrators. A stolen password alone is then not enough to use it.

**Decide on approvals before anyone starts.** "Ask for approval before changes" is on after the installation, and we recommend leaving it on. Switch it off only if you accept the risk described in section 4 and someone regularly checks the changes DeftWing makes.

**Keep Moodle's standard log switched on,** and keep its entries for at least 30 days. DeftWing makes no changes by script while that log is off.

**Limit who may add interactive content.** An uploaded HTML file, SCORM package or H5P activity can run code in the browser of whoever opens it, and act in Moodle as that person. That risk exists in every Moodle site. With DeftWing it is more serious, because such code can also use DeftWing as that person and approve its changes. Check which roles may add this content, and allow only people you trust. Site administrators who use DeftWing should not open such content from people they don't know.

### For whoever manages the server

**Make Moodle's code folder read-only for the web server.** Then nobody can install a plugin through Moodle's own pages, whether through DeftWing or with a stolen administrator account. New plugins and updates go through your normal way of deploying code.

**Keep DeftWing's keys out of the database.** The installer does this by default. The example settings file that comes with DeftWing contains the line `KEY_PROVIDER=local`, and you make your site's settings file, `/etc/deftwing/sites/<site>.conf`, from that example. Leave the line in: without it the installer stops before it changes anything. The line keeps the connection key (section 6) in a file, so that someone with only a copy of the database cannot act as people on your site through DeftWing.

**Switch web search off if your policy asks for it.** Set `DEFTWING_WEB_SEARCH=0` in `/etc/deftwing/<site>/agent.env` and run `systemctl restart deftwing@<site>`. DeftWing can then still open a public page that someone names, and pages it links to.

**Check your firewall habits.** If you reload your own nftables rules with a file that contains `flush ruleset`, DeftWing's table disappears, and the firewall no longer keeps the service out of your private network. Run `systemctl restart deftwing-egress` afterwards.

**Keep the server secure.** Anyone who takes over the server also controls DeftWing. Install security updates promptly, and allow SSH access with keys only.

**Ask us before you make a test copy.** A copy of the site needs a server of its own, credentials of its own for DeftWing, and outgoing mail switched off, so that it cannot email real people. On another MySQL or MariaDB server, DeftWing's triggers can also stop Moodle on the copy from saving settings, even when DeftWing itself is not running there. We tell you how to prevent that. The copy contains real personal data, so protect it like the live site.

## 6. Keys and backups

DeftWing uses one file from Solin and two keys that the installer makes on your server. They are easy to confuse. The one to guard most carefully is the key file. If it is lost and you have no backup, nobody can open the passwords and keys DeftWing has stored, not even Solin. The site then needs new ones, and DeftWing is unavailable until that is done.

| File | What it is for | If it is deleted |
| ------- | --------- | --------- |
| **The key file,** `/etc/deftwing/keys/<site>.key` | Made on your server. It protects everything DeftWing stores encrypted in the database. Solin has no copy | DeftWing keeps running until its next restart. After that it does not start, and it cannot be updated. **Do not restart DeftWing or the server. Restore the file from your backup first;** nothing is lost then. Without a backup, contact Solin before you do anything else. We help you give the site new keys (`deftwing-setup --new-keys`), and DeftWing is unavailable until you have uploaded a new credentials file from us. Conversations and settings stay. Scheduled requests have to be made again, and the helpdesk has to be connected again, including each person's own sign-in. Back up the new key file right away, because the old backup does not work for it |
| **The connection key,** `deftwing/shared.key` in Moodle's `secret` folder | Made on your server. It proves to the service that a request comes from your site | DeftWing stops. Run the installer again (section 7), and it puts the key back |
| **The credentials file** from Solin (its name ends in `.swc`) | Your license and your access to the AI. You upload it once | Nothing is lost: DeftWing keeps it in the database. If you ever need it again, we send you a new one |

Also leave these alone when you clean up the server:

- the rest of `/etc/deftwing`, which holds DeftWing's settings.
- the folders under `/var/lib` that start with `deftwing`.
- the folder `deftwing` in Moodle's data folder. DeftWing does not work without the files in it. If any of them is lost, restore it from your backup of the data folder, with its owner and rights. If you have no backup and only `deftwing/service/<site>.boot` is missing, run this as root: `deftwing-setup --resync /etc/deftwing/sites/<site>.conf`. It makes the file again and nothing is lost, as long as the key file is still there. If the database is on another server, it needs the database administrator's login, as the installation did. If more is missing and you have no backup, contact Solin.
- the folder `deftwing` in Moodle's `secret` folder, which holds the connection key.

Moodle's own data is not affected when one of these files is lost.

### What to back up

Most of what DeftWing keeps is in Moodle's database and data folder, which you already back up. That includes the files people uploaded or made in a conversation. The folder `/var/lib/deftwing` holds working copies only and doesn't need a backup. Check these points:

- **The key file has a backup of its own,** apart from the database backups. Someone who has both can act as people on your site through DeftWing. When you restore the file, give it the same owner and rights: owner root, group `deftwing`, mode 0440.
- **The data folder backup runs as root and is complete.** It must include the folders `secret` and `deftwing`. The web server's user cannot read everything in them.
- **The installer's settings file has a copy:** `/etc/deftwing/sites/<site>.conf`.
- **The database and the data folder are backed up together, in the same run.** Run the installer again after every restore. If the two copies do not match, DeftWing can stop until the installer has settled the difference and a site administrator has confirmed the settings. The installation guide describes this.

Someone with a copy of both the database and the data folder can act as anyone on your site, with or without DeftWing, so protect those backups like the site itself. A database backup also contains the conversations that were stored at that moment, for as long as you keep it.

DeftWing encrypts the passwords, keys and access codes it needs for its own work before it stores them in the database. It does not encrypt conversations, the files in them or scheduled requests. Anyone who can read the database or one of its backups can read these, including a password someone typed into a conversation. So encrypt the backups, and the database server's disk if your policy asks for that.

## 7. Updates and checks

DeftWing is updated in two parts: the plugin first, as any Moodle plugin, and then the package, which runs the installer by itself. Keep the package out of automatic updates, and test an update on a copy of the site first, as you would for Moodle itself.

Run the installer again yourself after every Moodle upgrade, after installing or updating another plugin, and after every change to `config.php`, as root: `deftwing-setup /etc/deftwing/sites/<site>.conf`. It renews DeftWing's database rights, its copy of your Moodle configuration and the protection of Moodle's log. If you skip it, DeftWing may not be able to use new tables, and Moodle's log may no longer be protected against scripts.

Every run needs the database administrator's login, also the run that a package update starts. With the database on the same server, the installer normally logs in as the server's root user and needs no password. Otherwise it reads the login from a file. Make sure that only root can read that file.

A run restarts DeftWing's service, which breaks off requests that are running at that moment, and reloads Apache and a PostgreSQL on the same server. Choose a quiet moment, also for a package update.

| Check | Who and how often | Where | When to act |
| ------ | ------ | ----------- | ------------- |
| The service is running | Server, continuously | `/deftwing-svc/health`, on your site's address | No answer, or an answer that does not start with `{"ok":true` |
| Refused connections | Server, weekly | `nft list table inet deftwing_egress` | The number of refused packets rises suddenly. It starts at zero again when the firewall is reloaded |
| Changes made by scripts | Moodle, weekly | Moodle's logs, event "DeftWing carried out a change" | A change that nobody recognizes, or one that started and has no result |

**If you don't trust what you see,** stop the service with `systemctl disable --now deftwing@<site>`. Keep the logs, check recent changes to Moodle's settings, and contact us. Stopping DeftWing does not undo earlier changes, nor anything a script has arranged to run later.

The health address needs no login. It also shows DeftWing's version and how much of the month's usage has been spent, so we advise you to limit it to your monitoring system.

Your subscription includes an amount of usage per month. When it is used up, no new requests can start until the next month, or until you get extra usage.

## 8. Risks that remain

- **DeftWing looks things up without asking for approval.** For a site administrator that can be almost anything in the Moodle database, including personal data, and it goes to the AI provider as part of the request. DeftWing filters out the passwords and keys it recognizes in the database, but a script written to disguise them could get past that filter.
- **A script that makes changes has great power.** It can change almost any data on the site. Through Moodle's settings it can also arrange for something to run later as the web server's user, as a site administrator can. That then runs outside DeftWing's container and firewall. When a script waits for approval, the card shows the script's code and what DeftWing found in it under Details. That overview is a guide and can miss something. If nobody on your team can read PHP code, don't approve a script you are unsure about, and ask us first. With approvals off, a script that makes ordinary changes runs without a card.
- **The AI can still be misled by text it reads.** No AI model is immune, and an attacker who keeps trying has a better chance. The limits in section 4 reduce the damage, but people should still read what DeftWing proposes and what it reports afterwards.
- **Data could leave through the web.** A misled AI could put something from your site in a search. In a conversation it can open only addresses that someone named, that a search found or that an earlier page linked to, and any address these redirect to. A scheduled request can also open an address in its own text, and the AI writes that text. To reduce the risk from searches, switch web search off. To reduce the risk from scheduled requests, leave "Ask for approval before changes" on, so that the person who asked sees the text before it is scheduled. Or stop people from scheduling requests, and delete the ones that already exist.
- **Data can be emailed to other users of the site.** Read the recipients and the text on the approval card before you approve.
- **Harmful interactive content can use DeftWing** as the person who opens it, and can approve changes (section 5).

## 9. Who does what

| | Whoever manages the server | Whoever manages Moodle | Solin |
| ----- | ------- | -------- | ------- |
| Before the installation | Prepares the server and, with our advice, a test copy | Decides who may use DeftWing, and arranges the data processing agreement with Solin | Checks your site's configuration with you, and supplies the software, the installation guide and the credentials file |
| Installation | Installs the plugin and the package, runs the installer and copies the key file | Uploads the credentials file, selects who may use DeftWing, and sets approvals, dictation and scheduling | Helps, or carries out the installation if we agree on that |
| Afterwards | Security updates, backups, DeftWing updates and the server checks | Reviews who has access, and checks the changes made by scripts | New versions, and help when something does not work |

Questions, a fault or a security concern: info@deftwing.com.

## Checklist before DeftWing goes live

**Server**

- [ ] All security updates are installed.
- [ ] The web server cannot write to Moodle's code folder.
- [ ] The site's settings file contains `KEY_PROVIDER=local`.
- [ ] The key file has been copied to a safe place, apart from the database backups, and everyone who manages the server knows which files not to delete (section 6).
- [ ] The data folder is backed up as root, including `secret` and `deftwing`.
- [ ] Apache and PHP allow requests of up to 600 seconds, as the installation guide describes.
- [ ] Moodle's cron runs at least every 15 minutes.
- [ ] The DeftWing package is kept out of automatic updates.
- [ ] Web search is on or off, as you decided.
- [ ] The health address answers and is limited to your monitoring system, and someone is responsible for the checks in section 7.
- [ ] Outgoing mail is off on every test copy.

**Moodle**

- [ ] The data processing agreement with Solin has been signed.
- [ ] Only the agreed people may use DeftWing, and they have multi-factor authentication.
- [ ] Approvals, dictation and scheduled requests are set as you decided.
- [ ] Moodle's standard log is on, and its entries are kept for at least 30 days.
- [ ] Only trusted people may add HTML files, SCORM packages and H5P activities.
- [ ] DeftWing answers a test question.

[About DeftWing](../README.md). DeftWing is a trademark of Solin. Moodle is a registered trademark of Moodle Pty Ltd, and Totara is a trademark of its owner. Neither of them made or endorsed DeftWing.
