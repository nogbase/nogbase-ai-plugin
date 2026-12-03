# Nogbase

Nogbase helps real-estate brokers and property developers work with their
Nogbase inventory, including off-plan projects, from their AI assistant. This
plugin pairs the Nogbase connector with six skills that turn common sales
tasks into repeatable steps:

| Skill | What it does |
| --- | --- |
| Sales offer | A branded offer for one unit at the quoted or list price, with every payment-plan installment computed by Nogbase, the offer terms and fees, and your company letterhead. |
| Client shortlist | Turns a buyer's brief (budget and currency, bedrooms, area, handover window, booking and post-handover limits) into filtered searches and compares three to five options in one table. |
| Project brief | A project summary with the developer's published handover, unit mix and starting prices, payment plans, amenities, brochures, and sales contacts, in English, Arabic, or both. |
| Deal check | Nogbase's investment estimate for one off-plan unit: entry cost, the payment schedule, price against DLD sales, value scenarios with the sale at handover, break-even and, from a rent you give, the yield. Every figure shows its source and as-of date, with Nogbase's disclaimer; it is an estimate, not financial advice. |
| Nogbase actions | Changes in Nogbase, such as a unit's price, a note on a lead, a hold, or any other Nogbase API operation your role allows. It reads the record first, shows you the change in plain words, and makes it only after you say yes. Changes that need approval wait for it, and large jobs use Nogbase's own import and bulk tools with a preview first. |
| Deal desk | A deal worked end to end: live stock found by name or from a brief (closest matches when nothing fits exactly), checked against DLD sales and Ejari rents, a unit evaluated off-plan, after handover or as a resale, with or without a mortgage, projects compared side by side, a permanent PDF or Deal Report link for your buyer, and then the next step your workspace allows. Every figure shows its sample size, source and currency; thin samples are withheld, never guessed; it states facts, not financial advice. |

## Install

- **Claude** (claude.ai and the Claude apps): the connector and this plugin,
  [Nogbase in the Claude directory](https://claude.ai/directory/nogbase).
- **ChatGPT**:
  [Nogbase in the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6ab582e45b5481919e74c6db3f72a18f).
- **Claude Code**: `/plugin marketplace add nogbase/nogbase-ai-plugin`, then
  `/plugin install nogbase@nogbase-ai`.
- **Codex**: `codex plugin marketplace add nogbase/nogbase-ai-plugin`, then
  `codex plugin add nogbase@nogbase-ai`.
- **Any other assistant**: add the connector URL `https://api.nogbase.ae/mcp`
  as a custom connector.

<!-- prompts:start -->
Try:

- **Shortlist for a buyer:** "Find off-plan 2-bedroom apartments in Jumeirah Village Circle under AED 1,500,000 with a 60/40 payment plan."
- **Compare units for a buyer:** "Compare units B1201 and B1204 in Hesperine Circuit for my client: price, size, floor, payment plan and handover."
- **Sales offer for a unit:** "Prepare a one-page sales offer for unit 518 in Hesperine Arena at AED 1,000,000 on my company letterhead."
- **Offer as a WhatsApp reply:** "Write a WhatsApp reply to my client with the offer for unit 518 in Hesperine Arena at AED 1,000,000."
- **Deal-check a unit:** "Deal-check unit 518 in Hesperine Arena at a rent of AED 90,000 a year: what would the buyer make selling at handover?"
- **Project brief in Arabic:** "Write a project brief for Hesperine Arena in Arabic."
- **Project facts:** "Tell me about Hesperine Circuit: developer, handover, amenities and payment plans."
- **Available units in a project:** "Which 1-bedroom units are available in Hesperine Circuit? List them cheapest first with size, floor and price."
- **Explain a payment plan:** "Explain the payment plan for unit B1201 in Hesperine Circuit to my client: each installment, its amount and when it is due."
- **Price against DLD sales:** "How does the price of unit 518 in Hesperine Arena compare with recent DLD sales in the area?"

جرّب:

- **قائمة مختصرة لمشترٍ:** «ابحث عن شقق على الخارطة من غرفتي نوم في قرية جميرا الدائرية بسعر لا يتجاوز 1,500,000 AED بخطة سداد 60/40.»
- **مقارنة وحدات لمشترٍ:** «قارن بين الوحدتين B1201 وB1204 في Hesperine Circuit لعميلي: السعر والمساحة والطابق وخطة السداد وموعد التسليم.»
- **عرض سعر لوحدة:** «جهّز عرض سعر من صفحة واحدة للوحدة 518 في Hesperine Arena بسعر 1,000,000 AED على الورق الرسمي لشركتي.»
- **العرض كرسالة واتساب:** «اكتب ردًا على واتساب لعميلي يتضمن عرض الوحدة 518 في Hesperine Arena بسعر 1,000,000 AED.»
- **فحص صفقة وحدة:** «افحص صفقة الوحدة 518 في Hesperine Arena بإيجار سنوي 90,000 AED: ماذا يحقق المشتري لو باع عند التسليم؟»
- **ملخص المشروع بالعربية:** «اكتب ملخصًا لمشروع Hesperine Arena باللغة العربية.»
- **معلومات المشروع:** «أخبرني عن مشروع Hesperine Circuit: المطوّر وموعد التسليم والمرافق وخطط السداد.»
- **الوحدات المتاحة في مشروع:** «ما الوحدات المتاحة من غرفة نوم واحدة في Hesperine Circuit؟ اعرضها من الأقل سعرًا مع المساحة والطابق والسعر.»
- **شرح خطة السداد:** «اشرح لعميلي خطة السداد للوحدة B1201 في Hesperine Circuit: كل قسط وقيمته وموعد استحقاقه.»
- **السعر مقارنة بمبيعات دائرة الأراضي والأملاك:** «قارن سعر الوحدة 518 في Hesperine Arena بمبيعات دائرة الأراضي والأملاك الأخيرة في المنطقة.»
<!-- prompts:end -->

## Requirements

A Nogbase broker or developer account. When you first use the plugin, your AI
application asks you to connect Nogbase: you sign in on the Nogbase page and
choose the workspace (company) the connection may use. To let the AI make
changes, allow changes when you connect; a connection without that permission
can only read, and you can reconnect later to allow changes.

## What the plugin connects to and what it does

- It connects to one service, the Nogbase connector at
  `https://api.nogbase.ae/mcp`, over OAuth. It contains no scripts, hooks, or
  executables, and it sends nothing to any other destination.
- The connector reads and changes Nogbase data within your own permissions in
  the connected workspace, and the skills ask you before each change. Every
  change is recorded as yours, and changes that need approval wait for it.
  Offers and briefs are written in your conversation; Nogbase does not store
  them.
- Results include only the projects and units your workspace may see. Locked
  projects show a short card until access is granted.
- Opening a file stored in Nogbase creates a five-minute link and an audit
  record, so the skills ask you before opening one. An export (such as a CSV
  of units) comes back as a link that expires after about 15 minutes; anyone
  holding the link can open the file until then.
- Nogbase sends your AI application only what the tools return: the Nogbase
  data your workspace may read that you ask about (inventory, projects, leads
  and other records), file names and short-lived links, your company's public
  branding, and the results of the changes you confirm. Bank account,
  identity-document, tax-number, password, token and API key fields are
  removed. Contact details on a record you ask about, such as a lead's phone
  number, are returned like its other fields.
- Coding agents with a terminal, such as Claude Code and Codex, can read and
  change workspace data with the separate `nogbase-api` plugin in the same
  marketplace.

## Links

- Documentation: https://nogbase.ae/ai-connectors
- Privacy policy: https://nogbase.ae/privacy
- Terms of service: https://nogbase.ae/terms
- Support: support@nogbase.ae or https://nogbase.ae/support

See [CHANGELOG.md](CHANGELOG.md) for release notes.
