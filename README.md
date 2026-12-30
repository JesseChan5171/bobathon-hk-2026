# Four roles for IBM Bob

Choose the teammate you need. Each role works independently. Start with a question, a file or one example of the behavior you want. You can change roles by starting a fresh chat and attaching the previous role’s work.

## Set up

Unzip the pack and open the folder containing this file in IBM Bob. In **Bob Settings → Skills**, check the four project skills. In **Agent** mode, type a command, select the skill, then describe your task.

For an existing project, copy the four folders inside `.bob/skills/` into the same location in your project. Keep each `SKILL.md` inside its own folder. To show hidden files in Finder, press **Command + Shift + .**. On Windows, use **View → Show → Hidden items**.

If you have the earlier nine-skill kit, use a clean folder for this edition. The Architect and QA folder names are shared. Avoid overwriting local edits.

## One feature, four conversations

| Select | Send this prompt |
| --- | --- |
| `/bob-pm` | A waitlist form accepts “alex@”. Ask me what counts as valid and what users should see when they correct a mistake. Save the agreed rules in requirements.md. |
| `/bob-architect` | Read @requirements.md. Design the simplest local solution. Show how the input changes the screen and save a small, testable task in design.md. |
| `/bob-dev` | Build the agreed task in @design.md using @requirements.md. Add tests and show me what you ran. |
| `/bob-qa` | Check the implementation against @requirements.md and @design.md. Try “alex@example.org”, then “alex@”. Run the relevant tests and save the observed results in review-notes.md. |

For this exercise, the team could require exactly one `@` with text on both sides and no spaces. Decide whether an invalid edit should clear an earlier success message. This is a simplified workshop rule.

If a check fails, give `/bob-dev` the failing case from `review-notes.md`. Ask `/bob-qa` to rerun it after the fix. Keep the two observations separate. Use fictional data and review proposed edits and commands.

[IBM Bob skill setup](https://bob.ibm.com/docs/ide/tutorials/use-skills)

<details>
<summary>How these roles were adapted from BMAD</summary>

The prompts distill each role’s perspective, communication style, decision principles and work product. They run without BMAD’s setup scripts, routing menus, configuration, plugins or ticket system. The Markdown filenames are local conventions for this workshop.

| Role | Upstream assets | What this edition keeps |
| --- | --- | --- |
| PM | [Mary, Analyst](https://github.com/bmad-code-org/BMAD-METHOD/blob/v7.3.0/skills/method/bmad-agent-analyst/customize.toml) and [John, PM](https://github.com/bmad-code-org/BMAD-METHOD/blob/v7.3.0/skills/method/bmad-agent-pm/customize.toml) | Look for evidence, challenge assumptions and let the team decide scope. |
| Architect | [Winston, Architect](https://github.com/bmad-code-org/BMAD-METHOD/blob/v7.3.0/skills/method/bmad-agent-architect/customize.toml) | Resolve the few decisions that teammates could implement incompatibly. |
| Developer | [Amelia, Developer](https://github.com/bmad-code-org/BMAD-METHOD/blob/v7.3.0/skills/method/bmad-agent-dev/workflow.md), [build](https://github.com/bmad-code-org/BMAD-METHOD/blob/v7.3.0/skills/method/bmad-agent-dev/references/build.md) and [debug](https://github.com/bmad-code-org/BMAD-METHOD/blob/v7.3.0/skills/method/bmad-agent-dev/references/debug.md) | Keep changes focused, reproduce failures and report test evidence. |
| QA | [Quinn, QA](https://github.com/bmad-code-org/BMAD-METHOD/blob/v6.0.4/src/bmm/agents/qa.agent.yaml) and [Amelia’s testing instructions](https://github.com/bmad-code-org/BMAD-METHOD/blob/v7.3.0/skills/method/bmad-agent-dev/references/test-e2e.md) | Keep QA independent, check user-visible behavior and separate product defects from test or setup failures. |

[Upstream license](https://github.com/bmad-code-org/BMAD-METHOD/blob/v7.3.0/LICENSE) · [Contributors](https://github.com/bmad-code-org/BMAD-METHOD/blob/v7.3.0/CONTRIBUTORS.md) · [Trademark notice](https://github.com/bmad-code-org/BMAD-METHOD/blob/v7.3.0/TRADEMARK.md)

```text
MIT License

Copyright (c) 2025 BMad Code, LLC

This project incorporates contributions from the open source community.
See [CONTRIBUTORS.md](CONTRIBUTORS.md) for contributor attribution.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

TRADEMARK NOTICE:
BMad™, BMad Method™, and BMad Core™ are trademarks of BMad Code, LLC, covering all
casings and variations (including BMAD, bmad, BMadMethod, BMAD-METHOD, etc.). The use of
these trademarks in this software does not grant any rights to use the trademarks
for any other purpose. See [TRADEMARK.md](TRADEMARK.md) for detailed guidelines.
```

</details>
