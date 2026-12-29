# Chartd for Grok Bot

Find public events in the US and Canada, compare dates and venues, and plan an event of your own. Version 0.7.0 adds an optional Chartd connection for personal lists and host reports.

## Get started

In Grok Bot, open **Connect apps**, search for **Chartd** and choose **Connect**.

The attendee and host skills use one remote connector. If you're using the plugin, you already have its server configuration. For manual setup, the remote HTTPS MCP address is `https://mcp.chartdapp.com/mcp/grok-accounts`. A manual connector provides the six tools without the two bundled skills.

Start with “Show me two upcoming events in Toronto or Hamilton as cards.” Browsing public events needs no Chartd account. When cards are unavailable, ask for local times and event links. For a nearby search, choose a city or a public event as the starting point. Distances from an event are straight-line estimates.

## Connect your account

In a private chat, try “Which events do I have tickets for?” Follow the connector's sign-in prompt, check the account on Chartd and review the requested permissions. Enter credentials and sign-in codes only on Chartd. If the client shows a disconnected app, open its connection settings and sign in before retrying.

- **Personal lists** include saved public events, RSVPs, ticket counts and events you host. Results can omit older activity, private events and purchases outside the connected account. A ticket count cannot be used for admission.
- **Host reporting** requires separate permission and an eligible primary host. Try “List my hosted events so I can choose one to check sales and attendance.” Reports show aggregate figures for one public event at a time. A sales total does not establish a payout.
- **Disconnect** by asking “Disconnect this Chartd session.” This revokes the current grant and leaves your saved events, RSVPs and tickets intact. You can also [manage access on Chartd](https://chartdapp.com/connect/grok). Review which connections will be affected before you confirm.

Open an event on Chartd to save it, RSVP or check current admission options. Some events use an external ticket provider. Complete any purchase with the provider.

## Plan a listing or ticket change

Ask “Draft a listing for Maple Night Market at Cedar Hall, date undecided.” Paste the draft into **Import a Chartd draft** on [Create an event](https://chartdapp.com/host?new). Check the location, times and admission before you post.

For existing tickets, open [My events](https://chartdapp.com/host), select the event and copy a fresh snapshot from **Manage tickets**. Share only the export you want the assistant to process. Ask it to prepare a proposal, such as “Set VIP to USD 25 and leave quantities unchanged.” Review the proposal in **Manage tickets** and decide whether to save. If the revision changed, copy a fresh snapshot. Chartd prices are in US dollars. Requests in other currencies stay in the written plan.

## Privacy and support

Chartd receives your public search filters and selected event IDs. A nearby search may use a coarse city hint from your client. When you connect, the assistant can retrieve the lists and reports you authorize. Keep personal records in a private conversation. Avoid sharing passwords, admission codes, payment details, private addresses or attendee records.

[Chartd](https://chartdapp.com) · [Support](https://chartdapp.com/contact) · [Privacy policy](https://chartdapp.com/info#privacy) · [Terms of service](https://chartdapp.com/info#terms)
