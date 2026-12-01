# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** The Overloaded Delivery Driver. An experienced delivery driver who uses RouteLogic Velocity throughout the working day to manage stops, update delivery statuses, and complete proof of delivery.
- **Goal, what is this user ultimately trying to achieve?:** Complete deliveries quickly and accurately with minimal administrative effort, allowing him to focus on driving and handling packages.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Marking a delivery requires three screens and multiple taps, even when he is standing in the rain with a package in one hand. The frustration is severe enough that he has abandoned the intended workflow and started texting his dispatcher instead.
- **External tools, the outside platforms or tools the user is forced to use:** Text messages to the dispatcher: The driver reports a delivery by text instead of tapping through three screens (UXR-01).
WhatsApp group: The dispatcher says the team keeps one as "the real system" (UXR-02). That quote is from a dispatcher, so I'm assuming drivers use the group too.
Paper manifest: Five of seven drivers in the focus group carry one in case the app dies (UXR-12).
Morning route screenshots: A rural driver screenshots the route every day because the stop list won't load offline (UXR-06).
Phone calls to the office: After a crash, a driver had the stops read out to them, which cost about twenty minutes (UXR-03).
- **The process, the 3 to 5 manual steps the user takes to get the job done:** The 5 steps:
1. Complete the physical delivery: Hand over the package to the customer, often in difficult conditions such as rain.
2. Skip the app workflow: Avoid navigating the three screens and multiple taps required to mark the stop as delivered.
3. Open the messaging app: Switch away from RouteLogic Velocity to his phone's messaging application.
4. Text the dispatcher: Manually inform the dispatcher that the delivery has been completed.
5. Resume the route: Move on to the next delivery, relying on the dispatcher to have received the update.
- **Core frustration, the exact moment the process feels most “broken”:** The exact moment: Diego is standing outside a customer's property, in the rain, holding a package in one hand. He needs to mark the delivery as completed, but RouteLogic Velocity forces him to navigate three screens and multiple taps to perform this simple action.

At that moment, the app becomes an obstacle rather than a tool. Instead of fighting the interface, Diego gives up and texts his dispatcher to report the delivery.
- **The evidence, a specific quote or behavior from the research that proves this:** Direct user evidence

**Source: UXR-01 — Diego, Delivery Driver (3 years)**

> "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead."

**Supporting evidence: BUG-2055 — High Severity**

The bug report confirms that:

- Mark Delivered requires three taps across three screens.
- There is no single-tap completion option.
- It is the top frontline complaint.
- The friction drives users toward off-platform workarounds.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** 02-discovery/Journey-map.png
