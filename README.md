# TriageDeck

SOC alert triage and shift handover in the browser.

Feed it a SIEM alert export (CSV or JSON) and it gives you a risk-ranked triage
queue, MITRE ATT&CK mapping for every alert, and a shift handover brief you can
paste into the next shift's notes.

- Risk score is a 0-100 model over six factors: severity, asset criticality,
  ATT&CK impact, threat intel, correlation and recency. Every point is shown in
  the alert drawer, so the ranking can be explained rather than trusted.
- 39 ATT&CK techniques with tactic, detection signal and a short analyst playbook.
- SLA timers per band, statuses, notes, keyboard triage (j/k, e, c, x).
- Handover brief as Markdown: snapshot, ranked open items, closures, host
  clusters, repeated external sources, recommended first actions.

Everything runs locally in the browser. No backend, no accounts, no analytics,
no network requests. Alert data never leaves the device.

Built as a single static page: open `index.html`.
