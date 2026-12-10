# Jack-Of-All-Trades

A jack of all trades is a master of none, but oftentimes better than a master of one. Obsidian vault of all my collected knowledge from mathematics, data science, finance and more.

## Structure

Notes are organized by **subject domain, then concept** — never by course or degree. A concept only gets one note even if it showed up in several courses (BSc and MSc). Under each numbered domain folder, the subfolders are concepts (`01/Linear Algebra`, `03/Martingales`, `07/Option Pricing`), optionally with a unit subfolder (`02/Bayesian Inference/Decision Theory`).

Each note's frontmatter records `domain`, `course` (= the concept folder, a legacy key name), `unit` (= subfolder, if any), `level` (BSc/MSc), `status` (`empty` → `seeding` → `drafted` → `reviewed`) and, where it came from a course, `course_code`, `course_name` and `course_unit` (the course's own chapter label).

- `00 Map of Concepts/` — one MOC per course: the course's index into the concept folders (live Bases table filtered on `course_code`), narrative, concept map, open questions. Start here.
- `01`–`09` — domain folders (Mathematical Foundations, Probability & Statistics, Stochastic Processes, Optimization & Control, Dynamic Programming & RL, Machine Learning & AI, Finance & Markets, Cybersecurity, Computer Science & Data Engineering), each holding concept folders.
- `Resources/` — inbox for slides/homework/PDFs, kept **by course** (`Resources/<domain>/<course>/`) because source material is per course, used to ground note content. Entirely gitignored except its README: it holds copyrighted course material, past papers and solutions, and graded work, none of which belongs in a public repo.

See the vault strategy note (in the Claude project) for current status and the plan for filling in the remaining stub notes.
