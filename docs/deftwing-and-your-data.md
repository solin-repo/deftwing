# DeftWing and your data

For the data protection officer and the IT team of an organization that uses Moodle or Totara

DeftWing is an AI agent inside your learning platform, made by Solin in the Netherlands. People ask it something in a sidebar, and it looks things up and carries out tasks on the site. This document describes which data goes where, how long it is kept, who processes it, and what you decide yourself. The data processing agreement between you and Solin contains the binding terms.

## Where your data is

| Part | Where it is | What it holds or receives | How long |
| --- | --- | --- | --- |
| The plugin and its conversations | In your site and its database | What people ask, the answers, the steps, results and files | 30 days after a conversation was last used, unless you choose another period. Results of scheduled requests: 30 days, adjustable from 7 to 365 days |
| The DeftWing service | On the server of your site | Working files, and a log with user numbers, names of tools and error messages, without the text of conversations | The log: as long as your server keeps logs |
| The AI model | At the AI provider, in Solin's account | For each request, what the task needs from the site | See "The AI model" |
| The platform's own log | In your site's database | Changes that DeftWing made and emails it sent, with user numbers, the purpose or subject, and the names of attached files | As long as your site keeps its log |
| Emailed results | In the recipients' mailboxes | Results that a user had DeftWing email to users of the site | As long as the recipients keep them |
| Backups | Where you or your hosting provider keeps them | Everything in the site's database at that moment, including conversations deleted since | As long as the backups are kept |
| Reports to Solin | At Solin; a partner who sold you the subscription gets the requests and usage notices by email | Version, number and cost of AI requests, notices about the monthly usage, and requests for extra usage or another plan. No conversations and no personal data | Not applicable |

When you or your hosting provider runs the site, your data goes straight from your server to the AI provider. It does not pass through a server of Solin's.

## What reaches the AI model

The AI model reads what a task needs. That can include names, email addresses, enrollments, progress, grades and forum posts. When an administrator asks which learners haven't finished a course, the names and progress of those learners go to the model. For a site administrator, DeftWing can look up almost everything in the site's database, so the model can receive more than is strictly needed.

The model doesn't get the password of your database or the access key for the AI. DeftWing also filters out passwords and keys that it recognizes, but a filter can miss one.

Solin doesn't use your data to train AI models. Anthropic's commercial terms, under which Solin uses the model there, don't allow Anthropic to train its models on it either.

Under the data processing agreement, you don't use DeftWing for special categories of personal data (such as data about health, religion or ethnic origin), for data about criminal convictions and offenses, or for data about people under 18, unless you have agreed on this with Solin in writing beforehand.

## The AI model

The model is Claude, made by Anthropic. We agree with you beforehand at which company it runs:

| | Amazon Web Services | Anthropic |
| --- | --- | --- |
| Where requests are processed | In the European Union. When that isn't possible, DeftWing stops until it is | In the United States or another country where Anthropic or its sub-processors work |
| What is kept | Nothing. The exception is content flagged as possible child sexual abuse material | Requests and answers for up to 30 days, and longer when they are flagged as a possible breach of the usage policy: up to 2 years, and the scores of that check up to 7 years |
| Does Anthropic receive your data? | Not the requests and answers. It does receive the search terms when web search is on | Yes |

Web search is separate, and it is on after the installation. It always goes to Anthropic and is processed outside the European Union, also when the model runs at Amazon. Anthropic receives the search terms only, and keeps them for the periods in the Anthropic column above. DeftWing refuses a search with an email address, a phone number that starts with + or 0, or the full name of someone on your site that it recognizes. It doesn't catch everything.

DeftWing can also open a public web page or picture, for example one that a user names or a search finds. That website then receives an ordinary request from your server. You can switch web search off. DeftWing can then still open a page that someone names.

When personal data goes to Anthropic, it is stored in the United States. Anthropic's data processing terms include the European Commission's standard contractual clauses for such transfers.

## Who processes your data

You are the controller, and Solin is your processor. The AI provider is Solin's sub-processor. When Solin also hosts your site, Solin processes all data on the site for you, and its hosting company is a sub-processor as well. The data processing agreement names every sub-processor. Solin tells you at least 30 days before it adds or replaces one, and you can object. If one has to be replaced sooner to keep DeftWing available or secure, Solin tells you as early as it can, and you can object before the new one receives personal data.

When you give Solin access to your site or send it information for support, Solin can see the personal data in it. Solin uses it only for that support. The companies that Solin uses for support, such as Google for email, are in the data processing agreement. They can process data outside the European Economic Area. Send no more personal data than the question needs.

If you connect a helpdesk, DeftWing shows its tickets to your support staff. Only a ticket that someone hands to DeftWing goes to the AI model, with email addresses masked and without attachments or internal comments. Names in the text of the ticket are included.

## How it is protected

- DeftWing works with the rights of the person who uses it. You choose who may use it.
- The AI program and the scripts it writes run in closed-off environments without network access. Scripts use database accounts of their own, not your site's account. The account for lookups can't save changes.
- The service's own firewall keeps it out of your private network, apart from your site, its database and its name servers.
- Connections to the AI provider and to Solin are encrypted.
- Changes are recorded in the platform's own log.

Text on your site can try to mislead an AI model. These limits reduce what can go wrong, but they don't remove the risk. [Setting up DeftWing for Moodle securely](setting-up-deftwing-for-moodle-securely.md) describes the measures and the remaining risks.

## What you decide

- Which AI provider your site uses.
- Who may use DeftWing.
- How long conversations are kept.
- Whether every change waits for approval. This is on after the installation.
- Whether web search is allowed. This is on after the installation.
- Whether people may dictate. This is on after the installation. Some browsers send the audio to their maker, such as Google, Microsoft or Apple.

## What you arrange on your side

- Add DeftWing to your record of processing activities, with Solin as processor.
- Mention in your privacy notice that an AI model can process data of learners and staff.
- Consider a data protection impact assessment. We can supply the technical information for it.

DeftWing's conversations are part of Moodle's privacy tools and Totara's tools for user data, so you can export and delete the conversations of someone who used DeftWing. These tools don't find a person who is only mentioned in someone else's conversation. That mention goes when the conversation is deleted. They also don't reach what the AI provider still holds: it deletes that after the periods above.

Questions about this document: info@deftwing.com.

[About DeftWing](../README.md). DeftWing is a trademark of Solin. Moodle is a registered trademark of Moodle Pty Ltd, and Totara is a trademark of its owner. Neither of them made or endorsed DeftWing.
