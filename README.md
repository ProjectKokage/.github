# ProjectKokage/.github

Default issue forms for every ProjectKokage repository that has no forms of
its own. GitHub reads them from `.github/ISSUE_TEMPLATE/` in this repository.

| Form | Label | Title prefix |
| --- | --- | --- |
| `bug.yml`: 不具合を報告 / Bug report | `bug` | `[不具合報告]` |
| `feature.yml`: 要望を伝える / Feature request | `enhancement` | `[要望]` |

Blank issues stay available. A repository that adds its own
`.github/ISSUE_TEMPLATE/` folder stops using these forms. Each label a form
sets must exist in this repository and in every repository that uses the
form. GitHub enforces `required` fields only in public repositories, so each
required field also says so in its description.

This repository must stay public. GitHub reads default files only from a
public `.github` repository, so making it private removes the forms from
every repository.
