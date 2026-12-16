# Security policy

iron-dust loads save games as plain JSON through typed accessors and never
deserializes Godot objects (`str_to_var`, `bytes_to_var`) or loads resources
from user-supplied paths. A save file that can run code or crash the game in a
way that corrupts other saves counts as a vulnerability.

## Reporting a vulnerability

Please report privately through this repository's **Security → Report a
vulnerability** tab (GitHub private vulnerability reporting), not a public issue.
I aim to acknowledge within a few days and to fix or explain within 90 days.
