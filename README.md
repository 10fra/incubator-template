# incubator

A working area for project ideas before they get their own repositories. Each idea starts here as one folder and collects its research and experiments as it grows. A project leaves through a spin-out, or it stops and keeps a short record of why.

To use this template, click **Use this template** on GitHub or copy the files. Then replace `<owner>` in the commands below with your GitHub account.

## Lifecycle

Each project declares one `status` in the frontmatter of its `README.md`. A project moves through these stages in order:

1. `idea` is a problem statement and a reason to care.
2. `research` collects sources and prior art, and runs spikes on the open questions.
3. `planned` means `plan.md` holds a scoped plan with a first milestone.
4. `spun-out` means the project moved to its own repository. The folder keeps a stub with the link.

A project can move to `abandoned` from any stage. The folder then keeps the reason in its decision log.

## Layout

Each project folder has a `README.md` with its status, goal, open questions, sources, and decision log. Add a `plan.md` with the scope and milestones when the project reaches `planned`. Throwaway code that tests one question goes in `<project>/spike/`.

Two top-level folders are not projects. `_template/` holds the starting files for a new project, and `docs/` holds the procedures that apply to every project. [`docs/research-procedure.md`](docs/research-procedure.md) explains how to research an idea and run a spike.

## Start a project

Copy the template and give the folder a short, hyphen-separated name. The folder name becomes the repository name at spin-out.

```bash
cp -R _template <project>
```

Then follow [`docs/research-procedure.md`](docs/research-procedure.md).

## Spin out a project

Run these steps from the repository root. `git subtree split` keeps the project's history, which a manual copy would lose.

1. Split the folder history into a branch:

   ```bash
   git subtree split --prefix=<project> -b spin-out-<project>
   ```

2. Create the new repository and push the branch to it as `main`:

   ```bash
   gh repo create <owner>/<project> --private
   git push https://github.com/<owner>/<project>.git spin-out-<project>:main
   ```

3. Delete the local branch:

   ```bash
   git branch -D spin-out-<project>
   ```

4. Replace the folder contents with a stub `README.md` that has `status: spun-out` and the repository link.

## Licence

[CC0 1.0](LICENSE). Copy and change anything without attribution.
