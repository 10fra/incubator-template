# AGENTS.md

Markdown-first planning repository. No build, no tests, no CI.

## Projects

Keep one project per top-level folder, and never put the files of one project in the folder of another. Start each new project from `_template/`. Throwaway code goes in `<project>/spike/`.

Keep the `status` field in each project `README.md` current. Record each decision in the project decision log with a date and a one-line reason.

## Research

Read `docs/research-procedure.md` before you research an idea, write an agent brief, or plan, run, or report a spike.

## Spin-outs

Use the spin-out procedure in `README.md`. `git subtree split` keeps the project history; a manual copy loses it. After a spin-out, leave the folder alone except for its stub, and make changes in the new repository.
