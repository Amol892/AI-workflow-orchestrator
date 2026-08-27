# PostgreSQL major version upgrade checklist
1. Check pgvector's confirmed compatibility window before upgrading Postgres.
2. Default to an N-1 cadence (run 17 while 18 is current) unless a specific feature is required.
3. Test in staging against the Checkpoint & State Store service before touching prod.
