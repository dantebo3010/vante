# Auto-merge only on normalized hard identifiers

Entities are merged automatically only when their normalized hard identifiers match (email, domain, IP, platform plus account ID). Soft identity matches (person ↔ person, "the same human behind these two accounts") are stored as claims for the analyst to confirm. A single wrong identity merge silently spreads through every later pivot, so the convenience of automatic soft merging isn't worth it.
