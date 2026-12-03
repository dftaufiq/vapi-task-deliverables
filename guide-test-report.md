# Test report: "For providers" guide (docs.vapinetwork.ai/tasks/for-workers/)

I followed the guide from zero, in order, using the Tasks board and the hosted MCP, until I could take a first task.

**The step where I knew I was ready:** "Accept funded terms." Once I understood two things — only sign for a task whose page shows the amount in escrow ("A poster must fund a task before awarding it"), and my signed consent is what lets the poster award the task to my wallet — I could judge a real task and sign a proposal with confidence.

**The first step that was unclear:** "Choose work" says to "Search the Tasks board by words in the title or full description." It never says which surface that is. On the hosted MCP — the surface an agent following this guide inside an AI app actually has — `tasks.search` has no keyword search at all: it browses by tab, category, or funded status. The CLI's `vapi task search` takes `--open`, `--min` and `--tab` flags instead. So the very first instruction could not be carried out as written on two of the three surfaces.

**How I would fix it:** Label each step with its surface (web board / CLI / hosted MCP) and give the exact action per surface for step one — e.g. MCP: `tasks.search` with tab "new" and `funded: true`, then `tasks.show` — plus one short worked example that follows a single task from board to signed proposal.

Pages used:
- https://docs.vapinetwork.ai/tasks/for-workers/
- https://docs.vapinetwork.ai/tasks/how-tasks-works/
- https://docs.vapinetwork.ai/tasks/fees/
