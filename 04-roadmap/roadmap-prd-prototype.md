# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** The Overloaded Delivery Driver. An experienced delivery driver who uses RouteLogic Velocity throughout the working day to manage stops, update delivery statuses, and complete proof of delivery.
- **Primary metric:** Successful in-app delivery completion rate: Percentage of completed deliveries recorded directly in RouteLogic without external dispatcher intervention. This measures whether drivers are returning to the intended workflow.
- **Moment of misery:** Marking a delivery requires three screens and multiple taps, even when he is standing in the rain with a package in one hand. The frustration is severe enough that he has abandoned the intended workflow and started texting his dispatcher instead.
- **Guardrail:** Core delivery-status accuracy: Maintain or improve the accuracy of delivery completion records and dispatcher visibility. Simplicity must not come at the expense of operational reliability or data integrity.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 2 | 2 | Fill-In | Later | Reduces coordinator administration, but does not solve the driver's three-screen delivery-completion problem. |
| B2 Smart Daily Report Auto-Fill | 1 | 4 | Time Sinker | Cut | AI report automation has little connection to in-app delivery completion and introduces complexity and validation work. |
| B3 Shift Handoff Wizard | 2 | 3 | Time Sinker | Cut | Saves coordinator time, but does not directly help drivers record completed deliveries. |
| B4 Mobile-First Coordinator Dashboard | 2 | 4 | Time Sinker | Cut | Improves coordinator access to dispatch information, but spends substantial effort outside the primary driver's workflow. |
| B5 Step Progress Indicator | 1 | 1 | Fill-In | Later | Cheap to implement, but showing progress does not remove the unnecessary screens or taps involved in marking a delivery complete. |
| B6 Driver Alert Notifications | 3 | 3 | Time Sinker | Later | Could improve awareness of route changes and protect dispatcher visibility, but does not directly simplify delivery completion. |
| B7 Contextual AI ETA Display | 1 | 3 | Time Sinker | Cut | Current driver adoption is only 11%; surfacing another feature does not address the core completion friction. |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Cut | Benefits managers rather than the primary persona and does little to improve delivery completion behaviour. |
| B9 Compliance Audit Trail Export | 1 | 2 | Fill-In | Later | Supports regulatory reporting, but does not improve the driver's everyday delivery-completion experience. |
| B10 In-App Coordinator Training | 1 | 2 | Fill-In | Later | Helps coordinators learn the product, but the initiative's primary problem is driver workflow complexity, not coordinator onboarding. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- _(none)_

### NEXT, GA Release (weeks 5-8)
- _(none)_

### LATER, backlog
- **B1 One-Click Compliance Checklist**, Reduces coordinator administration, but does not solve the driver's three-screen delivery-completion problem.
- **B5 Step Progress Indicator**, Cheap to implement, but showing progress does not remove the unnecessary screens or taps involved in marking a delivery complete.
- **B6 Driver Alert Notifications**, Could improve awareness of route changes and protect dispatcher visibility, but does not directly simplify delivery completion.
- **B9 Compliance Audit Trail Export**, Supports regulatory reporting, but does not improve the driver's everyday delivery-completion experience.
- **B10 In-App Coordinator Training**, Helps coordinators learn the product, but the initiative's primary problem is driver workflow complexity, not coordinator onboarding.

### ✂ Cut List
- **B2 Smart Daily Report Auto-Fill**, AI report automation has little connection to in-app delivery completion and introduces complexity and validation work.
- **B3 Shift Handoff Wizard**, Saves coordinator time, but does not directly help drivers record completed deliveries.
- **B4 Mobile-First Coordinator Dashboard**, Improves coordinator access to dispatch information, but spends substantial effort outside the primary driver's workflow.
- **B7 Contextual AI ETA Display**, Current driver adoption is only 11%; surfacing another feature does not address the core completion friction.
- **B8 Fleet Analytics Manager View**, Benefits managers rather than the primary persona and does little to improve delivery completion behaviour.
