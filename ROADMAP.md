# Design Brain System — Build Roadmap

A personal system that gives any free AI tool a consistent memory of your design taste, so you stop re-explaining yourself every session.

**What you're building, in one line:** a folder + a few files that carry your design rules and visual standards, which you feed into any free AI before every generation.

---

## Module 0 — Before You Start

**Goal:** Understand the pieces so nothing below feels like a black box.

| Piece | Job |
|---|---|
| `DESIGN_BRAIN.md` | Your rules, likes/dislikes, how to interpret briefs |
| `reference-sheet.png` | One composite image showing your best/worst work |
| Google Drive (`/Good` `/Mid` `/Bad`) | Where rated designs live |
| `DESIGN_LOG` (Google Sheet) | Running history — every design, its tier, your notes, tags |
| n8n | The automation that files things and keeps the log updated |
| Groq (free API) | Cheaply and consistently describes each image (color, mood, composition) — it does NOT judge quality, you do |
| Free AI chat (ChatGPT/Claude/etc.) | The actual "hands" that generate designs, per session |

**Tools to create accounts for now:**
- [ ] Google account (Drive + Sheets) — you likely have this
- [ ] n8n — either n8n.io cloud free tier, or self-hosted (Docker) if you want zero limits
- [ ] Groq — console.groq.com, free, no card needed
- [ ] GitHub account — for backing up your text files (not images)

---

## Module 1 — Set Up the Skeleton (Day 1)

**Goal:** Create the folders and files, even empty.

**Steps:**
1. In Google Drive, create a root folder: `DesignSystem`
2. Inside it, create three folders: `Good`, `Mid`, `Bad`
3. Create a Google Sheet called `DESIGN_LOG` with these columns:
   `date | tier | filename_or_link | your_notes | ai_tags_color | ai_tags_composition | ai_tags_mood | ai_tags_clutter`
4. Create `DESIGN_BRAIN.md` locally (template provided — see `/templates` folder) with just a goal statement for now, rest can stay placeholder
5. Leave `reference-sheet.png` for later — you need rated examples first

**Tool used:** Google Drive, Google Sheets, any text editor

---

## Module 2 — Backfill Your Existing Work (Day 1–2)

**Goal:** Seed the system with real history instead of starting blank.

**Steps:**
1. Gather your existing designs — everything you have an opinion on
2. Sort them into Good / Mid / Bad by dragging into the matching Drive folder
3. For each one, write a one-line note directly in the Sheet: why it's rated that way ("too busy," "exactly the vibe," "colors clash")
4. Don't worry about the AI tags column yet — that gets filled automatically in Module 3

**Tool used:** Google Drive, Google Sheets

---

## Module 3 — Build the n8n Automation (Day 2–3)

**Goal:** Automate the boring part — tagging and logging — so it happens without you doing it by hand.

**The flow, node by node:**
1. **Trigger** — either:
   - A Drive "watch folder" trigger (fires when a new file lands in `Good`/`Mid`/`Bad`), or
   - A simple n8n Form trigger where you upload the image + pick tier + write your note
2. **Send to Groq** — HTTP Request node calling Groq's vision-capable model with a **fixed prompt template** (see below) so every image gets the same structured fields back
3. **Parse the response** — Groq returns text; use a Function/Set node to split it into your fixed fields (color, composition, mood, clutter)
4. **Write to Sheet** — Google Sheets node appends a new row: date, tier, link, your note, + the parsed AI tags
5. **(Optional) Move file** — if trigger was a generic upload, sort into the correct tier folder automatically

**Groq prompt template to use in the HTTP node (keep this fixed, never freeform):**
```
Analyze this image and respond ONLY in this exact format, one line per field:
Colors: [dominant colors, max 3]
Composition: [layout type in a few words]
Lighting: [lighting style]
Mood: [1-3 words]
Clutter: [low / medium / high]
```

**Tool used:** n8n, Groq API, Google Sheets node, Google Drive node

---

## Module 4 — Find Patterns & Write Your Rules (Day 3–4)

**Goal:** Turn raw log entries into an actual rulebook.

**Steps:**
1. Sort/filter the Sheet by tier
2. Look for repeats — e.g. every `Bad` row has `Clutter: high`, every `Good` row has `Colors: 2-3 max`
3. Write each pattern into `DESIGN_BRAIN.md` as a plain rule: *"Avoid busy compositions — every low-rated design in my history was cluttered."*
4. Also add your own explicit likes/dislikes in your own words — things that might not show up as a pattern yet but you already know

**This step is manual and repeatable** — redo it every couple of weeks as the log grows.

**Tool used:** Google Sheets, text editor

---

## Module 5 — Build the Reference Sheet (Day 4)

**Goal:** One image that shows, not tells, what "good" and "bad" mean to you.

**Steps:**
1. Pick your 3–5 strongest `Good` examples and 3–5 clearest `Bad` examples — ones that best represent the patterns from Module 4, not just favorites
2. Composite them into one image, grid layout, good on one side / bad on the other (Canva, Figma, or even n8n if you want it automated later)
3. Save as `reference-sheet.png`, keep it in your root `DesignSystem` folder

**Tool used:** Canva/Figma (manual) or n8n image-composite workflow (automated, later upgrade)

---

## Module 6 — Daily Use Loop (Ongoing)

**Goal:** Actually use the system every time you generate.

**Every session, before generating:**
1. Open your free AI of choice (ChatGPT, Claude, Gemini, whatever)
2. Upload/paste `DESIGN_BRAIN.md`
3. Upload `reference-sheet.png`
4. Give your brief or Pinterest reference
5. Generate

**After generating:**
1. Rate the output — Good / Mid / Bad + your note
2. Feed it into the n8n form/trigger from Module 3
3. It gets tagged, logged, filed automatically

**Note:** within the *same* chat session, you don't need to re-upload — only for a new session or a different AI tool. Some platforms (ChatGPT Projects, Claude Projects) let you attach these files once at a project level so you never re-upload manually.

---

## Module 7 — Push to GitHub (Day 5)

**Goal:** Version-control your text files so your rules/history are backed up and you can track how your taste evolves over time.

**What goes in GitHub:** `DESIGN_BRAIN.md`, this roadmap, your Groq prompt template, any n8n workflow export (JSON)
**What does NOT go in GitHub:** actual design images (keep those in Drive — GitHub isn't built for large binary/image storage, and your images may be sensitive/client work)

See `GITHUB_GUIDE.md` for exact commands.

---

## Quick Reference — What To Use When

| Task | Tool |
|---|---|
| Store images | Google Drive |
| Track history | Google Sheets |
| Automate tagging/filing | n8n |
| Describe images cheaply | Groq (free API) |
| Actually generate designs | Any free AI chat (manual upload) |
| Store your rules over time | GitHub (text files only) |
