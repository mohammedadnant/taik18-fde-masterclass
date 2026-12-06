# Architecture (design draft)

ERP extracts → Fabric ingestion and validation → Lakehouse/Warehouse → Power BI semantic model → authorized read-only retrieval tool → Foundry agent → application. Replenishment recommendations are not purchase orders. A separately authorized workflow handles approved actions. Define freshness, identity propagation, RLS and failure handling before release.
