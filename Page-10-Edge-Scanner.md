<!-- Generated from the canonical handbook; edit the source guide and regenerate. -->
[Canonical source](../blob/3fbfb85fd2b08204058766a6f3f3eb91a353a6e6/docs/guide/pages/10-edge-scanner.md) · Bellomberg 0.8.0

# F10 — Edge Scanner

[Handbook](Home) · [Previous: F9](Page-09-Vol-Deck) · [Next: F11](Page-11-Agent-Chat)

![F10 Edge Scanner: Signals — English DEMO screenshot](../raw/3fbfb85fd2b08204058766a6f3f3eb91a353a6e6/docs/assets/screenshots/edge-scanner-en.png)

*English app screenshot with invented DEMO data. Analytics and histories are
authored synthetic snapshots, not results measured on a real account.*

Use the scanner to find signals worth investigating. It presents candidate
signals by category and strength, with the evidence available from its sources.

## Use it
1. Review source availability and the time of the latest scan.
2. Select a category or narrow the minimum-strength filter.
3. Read each signal's evidence and instrument identity before comparing ranks.
4. Open the relevant market, fundamentals or options context to test the idea.
5. Ask the relevant specialist what would invalidate the signal, then record
   your reasoning if it becomes an investment thesis.

The category filter works on the received signals. Changing a strength threshold
requests the corresponding view and can reuse the backend scan; a forced rescan
is a separate action. After a timeout, the backend may still be working: use the
retry action described by the page rather than queuing a forced rescan.
The last successful result retains its original threshold and age if a newer
request fails. Switching interface language does not launch another scan.

## Strength is not a probability
A ranking or strength score is a prioritisation rule, not a calibrated
probability of profit. Different signal families can have different definitions
and coverage. The scanner does not prove that a result survives transaction
costs, liquidity limits or an independent out-of-sample test.

Missing provider coverage can mean a category has no evaluable candidates.
A blank list does not automatically mean there are no opportunities, and a
populated list is not a recommendation to trade.

Compare a signal with your [mandate](Page-18-Mandate-Journal), current exposures
and time horizon. The scanner changes no holdings. Keep a research hypothesis
in the Journal; use [Decisions](Page-15-Decisions) when responding to a saved
committee recommendation.
