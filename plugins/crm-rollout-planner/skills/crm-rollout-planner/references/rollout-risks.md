# Rollout risks

The common risks in a large CRM rollout, with early warning signs and mitigations. Choose the ones that fit what the user described. Rate likelihood and impact from the user's situation, not from this guide.

## Data migration

- **What happens**: records arrive incomplete, duplicated or attached to the wrong owner, and users stop trusting the CRM in the first week.
- **Early signs**: no named owner for customer data; nobody has profiled the legacy data; migration is planned as a single run close to go-live.
- **Mitigation**: name a data owner for each object; profile and clean data at source before moving it; agree what not to migrate (old, closed or unused records can stay archived); run at least two full rehearsals with business users checking samples; sign off each rehearsal against agreed checks.

## Integrations

- **What happens**: the CRM goes live but quotes, orders, invoices or customer records do not flow, so users re-key data or keep the old system open.
- **Early signs**: connections are scoped late; the owning teams of the other systems are not in the plan; no test environment for the other systems.
- **Mitigation**: list every connection in the foundations phase with an owner on both sides; decide which system is the master for each kind of data; build and test the connections the pilot needs first; keep a manual fallback for each one during hypercare.

## Loyalty to the legacy system

- **What happens**: teams that know and like the old system, or built it, keep using it and argue the CRM is worse.
- **Early signs**: "it can't do what we do today" without specifics; requests to copy old screens exactly; the old system has no switch-off date.
- **Mitigation**: invite the legacy team into design early and use their knowledge of the traps; ask for the specific tasks the CRM must handle and test those in the pilot; set and publish the read-only and switch-off dates; show early wins from the pilot team in their own words.

## IT pushback

- **What happens**: central IT sees the CRM as a business-led project that adds risk, cost or another platform to support, and slows approvals.
- **Early signs**: security review not started; IT not in the steering group; the platform's place in the company's architecture is unclear.
- **Mitigation**: bring the IT owner in as a co-owner, not a gatekeeper; agree the security, sign-on and data residency approach up front; agree who supports the platform after go-live and how releases are managed; prefer standard features over custom code to keep the support load low.

## Procurement and licensing

- **What happens**: licences are bought for the full user count before adoption is proven, or terms limit how fast the company can add or remove users; renewal arrives before value is shown.
- **Early signs**: a single large purchase with no ramp; no one has mapped licence types to roles; the renewal date is not on the plan.
- **Mitigation**: align the licence ramp with the wave plan where terms allow; map licence types to roles so nobody pays for more than they need; put the renewal date and the evidence needed for it on the sponsor's calendar; involve procurement early so the commercial route does not delay the pilot.

## Other risks to consider

- **Sponsor fades**: the sponsor stops attending after kick-off. Sign: decisions wait weeks. Mitigation: a fixed short monthly slot, and a sponsor update that always asks for one decision.
- **Over-customisation**: every team asks for its own process. Sign: the backlog grows faster than it closes. Mitigation: a design authority that defaults to standard features and asks for the business case behind each change.
- **Managers not modelling use**: managers still ask for spreadsheets. Sign: pipeline reviews run outside the CRM. Mitigation: make the weekly review from the CRM a stated expectation from the sponsor.
- **Training too early or too generic**: users forget before go-live. Sign: training finishes weeks before the wave goes live. Mitigation: role-based training in the final days before go-live, with office hours after.
- **Busy periods**: a wave lands on year-end or a seasonal peak. Sign: a region asks to delay at the last minute. Mitigation: check each region's calendar when building the wave plan.
- **Employee consultation**: some countries require consultation before a system that records staff activity goes live. Sign: no one has checked. Mitigation: ask the company's own HR or legal team early; this plugin does not give legal advice.
