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
## Chat transcript

### User
Build me a CIN checker page for the FileSure project. It should validate a 21-character Corporate Identification Number segment by segment and decode each part for a customer. Keep it as one single HTML file with vanilla JavaScript, no build step, so it can be hosted on GitHub Pages. Add example buttons: a valid example, lowercase input, a bad first letter, a future year, and an unknown state code.

### Assistant
I built a single-file page. The format is [L/U][5-digit industry][2-letter state][4-digit year][3-letter class][6-digit registration]. cleanCIN trims spaces and uppercases the input, and validateCIN checks each segment separately so the user sees exactly which part is wrong instead of one generic invalid message. The page decodes listing status, industry code, state, incorporation year, company class and registration number.

### User
What about lowercase and spaces pasted from a document? And what should happen for a year in the future or a state code that does not exist?

### Assistant
Lowercase and surrounding spaces are cleaned before validation, so a pasted CIN still works, and the page shows the cleaned value. A future incorporation year is an error because a company cannot be incorporated in the future. An unknown state code or unknown company class is flagged segment by segment. I separated hard errors, which mean the CIN is not well-formed, from warnings, which mean it is well-formed but unusual.

### User
Test it properly. I want cases I can talk about in the video.

### Assistant
Tested 10 cases: valid CIN, lowercase version, spaces around the input, bad first letter (not L or U), wrong length, non-digit industry code, future year, very old year, unknown state code, and unknown company class. Each case produces a specific segment-level message, and the valid example decodes all six segments.

### User
Is there any safety issue with echoing the pasted input back on the page?

### Assistant
Yes. If pasted markup were inserted with innerHTML it could inject HTML into the page. I added escapeHtml and escape every user-supplied value before display, so pasted markup is shown as text and never executed.

### User
What does this checker actually prove, and what does it not prove? I need to be honest about that.

### Assistant
A CIN is self-describing: its six segments carry the listing status, industry, state, incorporation year, class and registration number, so the page can prove a CIN is well-formed and decode it. It cannot prove the company actually exists or is active. That needs a lookup against the MCA registry, which is out of scope for a static page. The page states this limit openly in a section titled what this proves and what it does not.

### User
Now help me with the submission. The FileSure page wants the live page, the code, my AI chats and a video.

### Assistant
The submission fields were checked on the FileSure project page on 28 December: a live page link open to anyone, a public GitHub repository, AI chat share links plus Markdown chat files in an ai-chats folder in the repository, and a video link of about five minutes showing screen, face and voice, explaining the project in your own words and not reading from a script. Talking points were prepared for the video, covering the demo, how the parts connect, decisions made and rejected, how the AI was steered, what the AI got wrong, and how it was fixed. The candidate recorded the video in his own words.

### User
Publish it: public GitHub repository, GitHub Pages for the live page, and the video as unlisted.

### Assistant
The public repository vikas0k/filesure-cin-checker contains index.html and README.md at the root and this chat file at ai-chats/claude-muse-chat.md. GitHub Pages serves the live page from the main branch root. The video was uploaded to YouTube as unlisted with the title FileSure CIN Checker - Vikas Jhade and audience set to not made for kids.
