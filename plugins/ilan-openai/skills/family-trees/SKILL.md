---
name: family-trees
description: Answer questions about the user's family using their ilan family trees — relatives, relationships, birth dates (Hebrew and civil), yahrzeits, and birthdays. Use whenever the user asks about family members, family relationships, upcoming birthdays, or their family tree, even without mentioning ilan by name.
---

# Family trees (ilan)

The `ilan` MCP server exposes the family trees the user can read at ilan.yesh-click.com. All tools are read-only and scoped to the user's own permissions.

## Tools

- `list_trees` — every tree the user can read, with per-tree permissions. Call this first when the tree is unknown; a user often belongs to several trees.
- `search_people` — name search in one tree or across all of them. Hebrew names work best; nicknames match too (e.g. שלי matches שלמה). Returns person ids, parent names, and a relationship label like "הבן של חיה אסתר וולף".
- `get_person` — full card: Hebrew and civil birth/death dates, parents, partner, children, contact details when permitted.
- `list_birthdays` — birthdays in the current Hebrew month, one tree or all of them.
- `get_tree_overview` — tree statistics: size, founders, generation count.

## How to answer

- Answer in the user's language. The data is Hebrew; keep Hebrew names as-is (use `<bdi>`-style isolation mentally — never reorder or transliterate unless asked).
- Hebrew dates matter in this domain. Always include the Hebrew date alongside the civil one when both exist.
- A death date means the person is deceased — use past tense and mention יahrzeit-relevant dates when asked about memorial timing.
- Relationship labels are relative to the family line, not necessarily to the user. If the user asks "how are we related", find the user in the tree first (their account-linked card), then reason through parents/partner/children chains using `get_person`.
- When a search returns no results, try variations: first name only, surname only, or a nickname.
