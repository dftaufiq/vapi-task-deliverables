# Beta-read notes: "How Tasks works" (docs.vapinetwork.ai/tasks/how-tasks-works/)

Read as someone new to vAPI, start to finish, without skipping.

## The three places I got lost

1. **The opening sections, before any story exists.** The page starts with shapes and a posting-restriction detour ("Where each shape can be posted": the website posts tasks only, an agent can also post a bounty through the hosted MCP, a pool cannot be posted for now). As a newcomer I did not yet know what a "shape" was or why posting location mattered, so the first screen raised questions instead of answering them. I only understood the opening after reading the lifecycle tables near the end and scrolling back up.

2. **The clocks.** The page introduces at least five different timers in different sections — a 7-day offer TTL, a 7-day review window (terms allow 1–14 days), a 24-hour cancellation grace, a 2-day dispute window, and the poster's shorter dispute window ("the earlier of the review deadline or 2 days after delivery", which is stated on the For workers page). Nothing collects them into one timeline, so I could not answer the basic question "if everyone does nothing, what happens on day 1, day 7, day 9?" without re-reading three sections and the separate Contracts clocks table.

3. **The provider bond.** The lifecycle table says "any bond is collected at acceptance" and the text points to Fees for outcomes, but this guide never says who sets the bond, how big it can be, or that it only exists on one-milestone tasks (that is on the Fees page: up to 20% of the task amount). I finished the guide unsure what accepting a task could cost me out of pocket.

## One thing I would cut

The **Pool lifecycle** section, or shrink it to two lines with a link. Pools cannot be posted on Base mainnet for now — the page says so itself — yet the pool gets a full lifecycle table with the same visual weight as tasks and bounties. It doubles the number of states a first-time reader has to hold in their head for a shape they cannot use yet.

## One question the guide did not answer

**If I am the provider and the poster simply never reviews my delivery, when is my money released, and do I have to do anything?** The guide's lifecycle goes from "Submitted — a delivery hash is recorded; review has started" straight to "Released / Refunded / Split", and it mentions the 7-day review window, but it never states the timeout path (an unrejected, undisputed submission can be finalized by anyone after the review window). I found that answer on the For workers page, not in this guide.
