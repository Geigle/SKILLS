---
name: import-skill
description: Import third-party skills into your project. Use then when you are asked to add or import a skill from a URL or another repo, with license and dependency checks.
license: MIT
metadata:
  author: Gage Geigle
  source: original
---

# Purpose
Import third-party skills into this project.



# Workflow
## 1. Targeting
Generally the user should provide a URL to their desired skill up-front. If they omitted the URL, assume they forgot and ask for it. Once you have the URL linking to the skill, begin the analysis phase.

## 2. Analysis
Some skills depend upon other skills, so check for links and verify whether those links contain dependencies for the target skill. Assemble a list of the minimum set of dependencies required to support the targeted skill and confirm with the user if they wish to continue importing the targeted skill, along with its dependencies. Skip confirmation if there are no dependencies. Also watch out for `references/`, `scripts/`, or `assets/` folders; those will need to be included.

### Working in Geigle/SKILLS repo:
Warn if the third-party skill is distributed under a more restrictive license than MIT. Create a new stub skill and credit the third-party author for the original idea, but the new skill must be created from scratch, rather than directly imported. Follow phase 3 accordingly.

### Working in any other public repo:
Warn if the third-party skill is distributed under a more restrictive license than your repo. Look for equivalent and license-compatible skills instead, then inform the user of the incompatibility with the original skill and suggest alternatives. In case the user persists, take special consideration for that skill to disclaim any modification of the source or its license, and any ownership of that content. 

### Working in private repos, skills directories listed under .gitignore, and any other directory outside a repo:
This is a matter of personal interest, conviction, and empowerment. Comply with the user's wishes and import the skill. If the skill is licensed under anything less permissive than MIT, Inform the user that the skill comes with obligations if they ever share their project. Keep credit text for the third-party author, the license, and a link to the original skill.

## 3. Import
For every skill discovered in Targeting and Analysis phases, perform the following:

### Working in Geigle/SKILLS repo:
Create a new stub skill and credit the third-party author for the original idea, but the new skill must be written from scratch, rather than directly imported.

### Working in any other public repo:
Copy the targeted skill text into a new `<skill-name>/SKILL.md` file. Also create a `<skill-name>/ATTRIBUTION.md` file to contain the attribution, license, and source URL.

## 4. Cleanup
Update [INDEX.md](../INDEX.md) to list the new skill.
