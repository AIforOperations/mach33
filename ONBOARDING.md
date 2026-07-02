# Onboarding a teammate

Hand-off guide for setting up a new person on the Figma to Klaviyo tool. The install is
clone-and-run: Claude does all the technical work; the person only clicks prompts and drops in
one file.

## Send them three things
1. The **shared Mach33 Claude account** login.
2. The **`.env`** file (it lives at `mach33/.env`) — the Klaviyo key; it is never in the repo.
3. **The quickstart below** — everything they need in one place, including the prompt they paste.

---

## Teammate quickstart (share this section)

Setup is clone-and-run. Claude does all the technical stuff. You only do two small things: drop
in one file, and (on Windows) restart the app once.

### Before you start, get these three things
1. The **shared Mach33 Claude account** login (this is what connects Figma, don't use a personal login).
2. The **`.env`** file you were sent (holds the Klaviyo keys, never lives in the repo). Save it
   somewhere easy, your Desktop is fine.
3. The **prompt** below.

### Step by step
1. Install **Claude Code Desktop** and sign in with the shared Mach33 account.
2. Open any empty folder in Claude Code.
3. Paste the prompt (below) and send it. Claude asks your first name once, then runs the whole
   setup on its own: installs git, Node, Python, Playwright, the image library, clones the repo
   into a `<your name>-Figma-to-Klaviyo` folder, and wires everything up.
4. When Claude pauses, **drag the `.env` into the folder it names.** It picks up on its own, you
   don't need to say anything.
5. Approve any password or install pop-ups when they appear.
6. **Windows only:** if Claude asks, quit and reopen Claude Code once, then type `go` to resume.
7. When it says it's ready, open the new **`<your name>-Figma-to-Klaviyo`** folder in Claude Code.

That's it. First run takes about 10-15 min (it downloads a browser). After that it's instant.

### To build a template
```
/figma_to_klaviyo <paste the Figma email link>
```
Claude reads the design, builds the Klaviyo template, verifies it on mobile, desktop, and dark
mode, and hands you the template id and editor link. For other languages, ask it to build the
replica in that language.

### The prompt to paste
```
Set me up for the Figma-to-Klaviyo tool and run the whole setup end to end, start to finish, without stopping to ask me what to do next. Ask me my first name once, then do it all yourself: install git, Node, and Python if they're missing, then clone https://github.com/AIforOperations/mach33 with a plain public git clone (no login) into a folder named "<my first name>-Figma-to-Klaviyo" and follow the SETUP.md inside it. Two things only I can do: I'll drag a .env file into that folder, so watch for it and continue on your own when it appears (don't wait for me to say anything); and on Windows you may need me to quit and reopen Claude Code once, in which case tell me exactly that plus the one word to type to resume. Approve everything you can yourself and only tell me when an OS password prompt needs my click. When it's fully set up, tell me it's ready.
```

---

## Before you roll this out
- Do **one real install yourself first, ideally on Windows**, to validate.
- Confirm the **Figma Connector** is on the shared Claude account (claude.ai -> Settings -> Connectors); everyone inherits it from there.
- Make sure the **`.env`** has the key you intend (rotate the dummy key first if needed).
