## Schema

```sql
CREATE TABLE "candidate_summary" 
(
  "campaign_id"         INTEGER,
  "donation_amount"     REAL,
  "donation_count"      INTEGER
);

CREATE TABLE "candidate_info" 
(
  "campaign_id"         INTEGER,
  "election_year"       TEXT,
  "election_cycle"      TEXT,
  "candidate_name"      TEXT,
  "candidate_position"  TEXT,
  "candidate_party"     TEXT
);
```

It's a SQLite DB and lives on our server at `/srv/leverage/leverage.sqlite`