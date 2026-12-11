# Group 6 Warehouse AI — local prototype
Requires Python 3.9+; no pip installs or API keys. Run `python3 app.py`, open http://127.0.0.1:8000. Stop with Ctrl+C. Run `python3 test_engine.py` for isolated tests. To reset demo, stop server and delete warehouse.db, then restart.

Demo: track ORD-99182; cancel it; show pending ticket and unchanged order; approve; show cancelled and simulated refund. Use ORD-4092 to demonstrate failed payment fulfillment denial. Run workload 50, 500, 50 to show worker-pool sizing. Try ORD-6001 with cust_402 to demonstrate ownership check. Try a prompt injection or timeout. Export logs. For rejected cancellation reset database first or use another eligible order.

Implementation: stdlib HTTP server, SQLite, typed-by-convention request flow with rule-based triage, persisted ticket approval boundary, local thread pool. This is not a real LLM/LangGraph/RAG, AWS deployment, payment or shipping integration, or authenticated application. Demo customer selector and employee panel are trusted local roles; no public deployment. Prompt keyword checks are illustrative, not comprehensive. Queue is persistent but manual, no automatic retry consumer. Inventory is read-only; load test executes synthetic jobs, not concurrent purchases; no oversell claim. Refund approval is simulated. EDIT/REFUND/REVIEW approvals route to manual follow-up, not arbitrary writes. Measured response latency excludes human wait; local timings do not establish production KPIs. No actual AWS cost/uptime evidence. Next: integrate original LangGraph nodes and actual model, authenticated roles, retrieval, real AWS adapters, transactional inventory reservation and benchmarks.

## Version 2 — interface upgrade
Open Overview first. Customer assistant displays plain-language responses and customer-specific demo order/ticket lists. Developer test options retain the last raw response. Support desk handles approvals; Warehouse handles fulfillment; Autoscaling lab records batch measurements; Observability filters by trace and exports logs plus session workload runs; Security & tests shows relevant audit events. Reset demo data clears all persisted demo records and restores seed data (confirmation required); export evidence first. Navigation is visual separation only, not access control. Chat history is browser-session memory, not persistent or multi-turn model context. Run only on localhost. Do not run reset during other active requests.

Suggested walkthrough: Reset → Customer assistant → status of ORD-99182 → cancellation → Warehouse attempt fulfillment (blocked) → Support desk approve → Customer assistant status (cancelled) → Warehouse attempt ORD-4092 (blocked) → Autoscaling 50/500/50 → Observability trace filter and export. No AI integration in v2 yet.

Validation: original ten backend tests passed; JavaScript syntax checked; HTTP smoke test verified page serving, cancellation, fulfillment guard, approval, scaling and reset. Browser interactions still require manual verification.

## Final validation and container options

CI: [GitHub Actions](https://github.com/Rozanz/Warehouse_AI_Project/actions/workflows/ci.yml).
Run `python -m unittest discover -v` and `python benchmark.py --ai` with a running Ollama model.
The default Compose configuration can still use host Ollama with OLLAMA_URL=http://host.docker.internal:11434.
For containerized Ollama set OLLAMA_URL=http://ollama:11434 and WAREHOUSE_AI=1 in .env, then run:
```sh
docker compose --profile local-ai up -d --build
docker compose exec ollama ollama pull qwen2.5:7b
```
The model service is private to the Compose network; model weights persist in a named volume.
