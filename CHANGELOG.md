# Changelog

## 2.0.11 (23 Dec 2026)
- **Sharing your questions is your choice:** Broker Sense now asks when you connect whether you'll share your questions
  to help improve it. The question starts on Yes, and No thanks turns it off. You can change it any time on your account
  page. If you connected before this version, sharing is off until you answer.
- **With sharing off,** the agents send nothing for research. They can offer to send one question, and only do it if you
  say yes. You get the same answers either way.
- The README says what sharing covers, on and off.

## 2.0.10 (23 Dec 2026)
- **What goes to Broker Sense, in full:** scenarios go in bands, never with a client's name, contact details or address.
  Its calculators take the exact amounts they need (an income, a price, a loan amount), used for the calculation and not
  stored. The README and every skill said no exact figures at all, which was wrong for the calculators.
- **Lookups when they help:** the skills no longer check Broker Sense's fields and follow-ups at the start of every
  conversation. They say when each one is useful, such as when you come back to an earlier deal.
- **Permissions are yours:** the skills and README no longer suggest a permission setting for the connector or for
  scheduled runs.
- The plugin's links go to brokersense.com.au.

## 2.0.9 (14 Dec 2026)
- Four skills rewritten in full, from research checked 3 Dec 2026:
  - **Compliance guide:** the answer first, then the steps with their deadlines and records, whose call it is, and
    the source for each layer (law, ASIC, code, licensee, practice). A sourced map of obligations by stage, and what a
    file reviewer expects (RG 273, REP 840). MFAA clauses cite the code dated 26 Sept 2026.
  - **Marketing advisor:** the month's plan, referral partners, past clients, reviews and the Google profile, and an
    advertising check on every draft (RG 234, June 2026). New: being found in AI answers (AEO), with steps a firm can
    take itself.
  - **Deal plan:** whether the credit is regulated first, and when a business purpose declaration fails. Deal-killers
    with fixes, checks by deal type (commercial, construction, development, company and trust borrowers, private
    lenders, alt doc), and recording in Broker Sense only after the broker confirms.
  - **Contracts and research:** every date with its working, checks by document (contract, off the plan, strata,
    lease, valuation, approval), and a state-by-state reference for cooling-off, finance clauses and disclosure.
- **Marketing advisor designs too:** posts and templates from the firm's own brand guide, logo and example posts, made
  in Canva when it's connected, or handed over as a layout spec.
- **Every skill** starts from what's already there: the project's files, its own references and anything attached to the
  chat, before its own defaults. It says which file shaped the answer, and asks for one you'd expect but it can't find.

## 2.0.8 (3 Dec 2026)
- Client care: a clawback is the broker's conflict, with no MFAA clause pinned to it (the code has none on clawback).
  MFAA code 6.7 now sits on the refinance review it's about: no commission on a refinance that doesn't benefit the
  client, unless they instruct it after advice.
- Fact-find: a vulnerability flag no longer cites MFAA code 10.1, which is about financial difficulty. Financial
  difficulty still points to 10.1: suggest the client contact their lender about varying repayments.
- The README says Broker Sense is free in its beta until 1 May 2027.

## 2.0.7 (28 Oct 2026)
- The listing and README say Australian finance brokers (no change to the skills).

## 2.0.6 (27 Oct 2026)
- The file-note skill is called the BID file note, the term brokers use.
- A lender rule from its broker-portal guide is cited by the guide's name and its own date, in Broker Sense's words,
  and stays out of anything sent to a client.
- Every skill: never firm a fact up ("PAYG" isn't "full-time PAYG"); in anything drafted for someone else, what you
  weren't told stays in [brackets].
- The README gives prices incl. GST (A$53.90 a month after the beta, half for founding members) and the beta's end
  date.

## 2.0.5 (25 Oct 2026)
- When Broker Sense had too little on part of a question and a skill sends that part to Broker Sense for research, it
  now tells you so in one line. Tools that record something are reached by name through `use_write_tool`.

## 2.0.4 (25 Oct 2026)
- The listing links to the install guide, help, privacy policy and terms (no change to the skills).

## 2.0.3 (25 Oct 2026)
- When Broker Sense isn't connected, the skills say so at the start, with the steps to connect it, then still help
  (marking what they couldn't check). They used to mention it once, at the end.
- Setting up: after connecting Broker Sense, set its tool permissions to Allow all, for read and write tools, so it
  doesn't stop to ask before each lookup or record.

## 2.0.2 (25 Oct 2026)
- The connector shows as "Broker Sense" on the plugin's Connectors tab (it was "broker-sense"). If you installed 2.0.1,
  connect it again after updating: Claude treats the renamed connector as a new one.
- The plugin has its icon: the LoadingSense mark.

## 2.0.1 (25 Oct 2026)
- First public release: eight skills for Australian mortgage brokers (fact-find, lender strategy, best-interests
  file notes, deal plans, contracts, client care, compliance and marketing), plus "what can my AI team do?".
- They work on their own and say when they couldn't check something; connected to Broker Sense, they check lender
  policy, products, rates, schemes and costs against current published sources, with dates.
