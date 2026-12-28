# Integration contract

Internal handoff notes from the build night, kept for reference. See the [README](../README.md) for an overview.

## Data handoff

- Esha ingests `data/workspace.json` (`slack_messages`, `emails`) and `data/policy.md`. Message IDs preserve source evidence. Rohan's later unavailability in `s09` overrides the broad date window in `s08` and `e02`.
- Rohan is the sole writer of `output/night_N.json`. Write to a temporary file and atomically replace the final file so readers do not see partial JSON.
- The UI accepts a bare list of `dataclasses.asdict(Trace)` records or an envelope containing `traces`, optional `trips`, and optional `lessons: list[str]`. `decision` stays nested. Additional envelope fields are allowed.
- Trip exports use the existing `Trip` shape. An optional `output/trips.json` array supplies trip cards when the envelope omits them. Esha's `output/lessons.json` array of `{night, route, trip_id, lesson}` records supplies lessons for the selected night. `output/lessons_N.json` is also supported.
- Ticks are integers 0–31. Demo fixtures display 22:00–05:45 in 15-minute steps; runner output uses tick indices without inventing a wall-clock time. Invalid records produce a visible warning. Money is in USD.
- Versioned exports also supply observations, execution_events, bookings, metrics, and run/memory/payment status. The UI plots eligible observed lows and shows rejected offers separately. It copies only approved display fields from payment records; credential paths and raw CLI output are never retained.
- The Payments & bookings tab shows exported execution states and simulated replacement savings. Link approval is a credential state, not a completed purchase. Offline memory is labeled explicitly.
- An optional `team_budget: {budget, booked}` night summary supplies `Team budget: $booked of $budget used` in the on-screen and downloaded morning brief. Both amounts are USD. The final snapshot appears only at tick 31; missing values are not inferred from BUY decisions.
- Comparisons match trips with BUY decisions in both nights and count the first BUY once per trip. They are labeled selected-fare differences, not realized savings. Payment/booking outcomes must be confirmed independently by the runner.

## Memory integration

Esha’s memory layer is included on main. The runner calls `setup()` once before Night 1, `log_trace()` on every tick, and `end_night(n)` after each night. `recall_context(trip_id)` supplies policy, the $500 Link request limit, and learned lessons. Run only one Cognee script at a time. Install memory dependencies from `requirements.txt` separately from the UI dependencies; on macOS, an OpenSSL load error may require `brew install openssl@3`.

