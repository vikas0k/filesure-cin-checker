# CIN Checker

A single-page tool that validates an Indian Corporate Identification Number (CIN)
segment by segment and decodes what each part means.

## Run it
Open `index.html` in any browser. No build step, no dependencies,
no network calls — everything runs on the page.

## How it works
A CIN is 21 characters in six fixed segments:

| Positions | Segment | Rule |
|---|---|---|
| 1 | Listing status | `L` listed / `U` unlisted |
| 2–6 | Industry (NIC) code | 5 digits |
| 7–8 | State of registration | 2 letters, checked against known state codes |
| 9–12 | Year of incorporation | 4 digits, not in the future |
| 13–15 | Company class | 3 letters (PTC, PLC, OPC, NPL…), checked against known classes |
| 16–21 | ROC registration number | 6 digits |

Input is cleaned first (spaces/hyphens removed, upper-cased), so lowercase or
spaced input still works. Each segment gets its own error message, so the user
learns *which* part is wrong instead of getting one generic "invalid".
Unknown state/class codes produce a warning rather than a hard failure, since
new codes can appear before this list is updated.

## What it proves — and what it doesn't
A CIN is self-describing, so this proves a number is **well-formed** and decodes
it. It does **not** prove the company exists or is active — that requires a
lookup against MCA master data, deliberately kept out of scope.

## Test cases
| Input | Expected |
|---|---|
| `U62013MH2023PTC411571` | Valid — unlisted, Maharashtra, 2023, private limited |
| `u62013mh2023ptc411571` | Valid (cleaned to uppercase) |
| `U62013 MH 2023 PTC 411571` | Valid (spaces removed) |
| `X62013MH2023PTC411571` | Invalid — first letter must be L or U |
| `U62013MH2099PTC411571` | Invalid — incorporation year in the future |
| `U62013ZZ2023PTC411571` | Well-formed with warning — unknown state code |
| `U62013MH2023PTC41157` | Invalid — 20 characters, registration number short |
| `` (empty) | No verdict shown |

## Built with AI assistance
Built with AI tools (explicitly allowed for this project). The core logic is in
two small functions — `cleanCIN` and `validateCIN` — kept dependency-free so
every line can be explained.
