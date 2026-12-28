# AI chat used for FileSure CIN Checker

Tool: Muse (Pip), AI tools explicitly allowed by FileSure.

## Summary of steering
- Asked AI to build a CIN checker validating segment by segment, decoding each part, with example buttons: valid, lowercase, bad first letter, future year, unknown state.
- AI built single-file HTML/vanilla JS, cleanCIN + validateCIN, state/class lists, warnings vs errors.
- Tested 10 cases: valid, lowercase, spaces, bad first letter, future year, unknown state/class.
- Safety fix: pasted markup escaped via escapeHtml before display.
- Honest limit discussed: well-formed CIN does not prove company exists; MCA lookup needed.
- Video outline prepared as talking points only; candidate recorded in own words.
- Submission fields checked on FileSure page 28 Dec: live page, public GitHub, AI chats, video link.
