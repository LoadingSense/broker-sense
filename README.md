# Broker Sense

[Broker Sense](https://brokersense.com.au) gives an Australian mortgage or finance broker's AI assistant current lender
policy, products, rates and costs, with the source and date on each rule. It covers more than 170 lenders (December 2026)
and works in Claude, ChatGPT and Microsoft 365 Copilot. It's made by [Trepside](https://trepside.com) in Melbourne.

This repository is the free Claude plugin: an AI team of eight skills for fact-finds, lender research, BID file notes,
deal plans, contracts, client care, compliance and marketing. Connect it to Broker Sense and every lender line and cost
comes with the lender's own document and its date. The broker checks the work and makes the decisions.

**Which Broker Sense is this?** The Australian one, at [brokersense.com.au](https://brokersense.com.au). It isn't connected
to BrokerSense, the UK affordability platform owned by Twenty7tec, or to Credit Sense. LoadingSense, the name you'll see
when you sign in, is the platform Broker Sense runs on, and Trepside makes both.

## Install

**Claude:** download `broker-sense.zip` from the [latest release](https://github.com/loadingsense/broker-sense/releases/latest)
(don't unzip it), then in Claude open **Customize → Plugins** and upload it. On the plugin's **Connectors** tab, connect
**Broker Sense**: sign in to LoadingSense and verify your credit representative number once. Then ask "what can my AI team do?"

**Claude Code:**
```
/plugin marketplace add loadingsense/broker-sense
/plugin install broker-sense@loadingsense
```

ChatGPT, Microsoft 365 Copilot, Grok and others: connect Broker Sense directly. Step-by-step for every assistant:
[brokersense.com.au/install](https://brokersense.com.au/install).

## What's inside

The plugin is in [`plugins/broker-sense`](plugins/broker-sense): its [README](plugins/broker-sense/README.md) lists the
skills, what Broker Sense costs, and how your clients' data is handled. Changes are in [CHANGELOG.md](CHANGELOG.md).

## Your questions, your choice

When you connect, Broker Sense asks whether you'll share your questions to help improve it. The question starts on Yes, and
No thanks turns it off. You can change it any time on [your account page](https://app.loadingsense.com/portal#sharing). With it
off, nothing goes to research unless you say yes to sending that one question. The plugin's
[README](plugins/broker-sense/README.md) says what sharing covers, and the [privacy policy](https://loadingsense.com/privacy#sharing)
has it in full.

## More about Broker Sense

- [What it does, with a real answer replayed](https://brokersense.com.au)
- [Lender policy by topic](https://brokersense.com.au/lender-policy): the rules lenders publish, each linked and dated
- [The MCP server](https://brokersense.com.au/broker-sense-mcp-server): its address, what it returns and who can use it
- [What it costs](https://brokersense.com.au/pricing)

## Support

Email [hey@brokersense.com.au](mailto:hey@brokersense.com.au). Free to install and use, including in your business; not
for resale ([LICENSE](LICENSE)). This repository holds the built package; it's published from our own source, so pull
requests can't be merged here.
