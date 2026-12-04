# GridPulse Devpost submission

## Inspiration

Grid emergencies ask households to reduce demand, but the advice is usually abstract. A resident hearing a conservation appeal still has to decide which breaker, charger or appliance matters and what the tradeoff is. GridPulse started as a way to make those household choices visible before the peak hour arrives.

## What it does

GridPulse is an offline browser simulator for household breaker-level demand during four illustrative ERCOT grid conditions. It lets the reader toggle and time-shift 8 residential circuits, compares the baseline and shifted 24-hour demand curves, and shows peak demand, bill, carbon and battery endurance inside the model.

The hero now states the peak-demand problem in one sentence and includes a 1-click Run 30s Judge Demo button. The demo restores the August emergency baseline, runs the deterministic load-shifting optimizer with four legal moves, applies the winning schedule to the live oscilloscope, and presents a verdict card with exact peak kWh shifted, kg CO2e avoided, daily cost saved and peak demand reduction.

A Load-Shift Advisor scores every legal one-step move with the same simulator, then builds a deterministic greedy plan under a move budget and an explicit comfort weight. The Policy and Outage-Survival Lab compares 5 policies across all 4 grid conditions, sweeps LFP battery capacity, exports a SHA-256 stamped brief, restores state through a strict `#gp=` bookmark and runs self-tests in the page.

## How we built it

The app is plain HTML, CSS and modular JavaScript with no build step and no runtime dependency. The engine, advisor and policy lab are separate pure modules, while the controller renders SVG telemetry and print output. Compliance tests walk the repository text, and live DOM tests execute the real modules against every important control.

Devin, an artificial intelligence coding assistant, helped prepare the submission narrative and copy edits under human direction.

## Challenges

The main challenge was making optimization honest. A naive search can simply open every breaker, so the advisor prices lost service with a comfort weight and never offers critical circuits for shedding. Endurance also depends on reserve floor and policy choices, so the battery sweep exposes those assumptions instead of hiding them.

The second challenge was scope control. The project does not connect to a utility feed, meter a real home or control hardware. Every weather, tariff, circuit and battery input is labeled as an illustrative planning value, and every recommendation is only the output of that visible model.

## Accomplishments

GridPulse combines a dual-trace demand oscilloscope, a breaker directory, a policy comparator, a battery sizing sweep, an audited export format and a printable one-page worksheet in a static page. The comparator evaluates 20 policy and condition cells with the same engine rather than hand-written result text. Strict bookmark decoding, formula-safe CSV export and digest verification are included without adding a service or dependency.

## What we learned

The interface has to separate a model output from a field measurement. Once that line is clear, the simulator can still be useful: it shows how one circuit decision affects peak load, cost, carbon and backup duration under consistent assumptions. We also learned that small accessibility and determinism details, such as focusable chart points and canonical export payloads, change a demo into a tool that can be inspected.

## What's next

Next steps are user-entered circuit catalogs, manual tariff and weather scenario editing, richer what-if comparisons and clearer explanations of model sensitivity. Any real household data should remain user supplied and local to the browser.
