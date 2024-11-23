# GitHub notes

## Visualisation tools

```bash
git log --graph --oneline --all
```
or 
```bash
git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
```
(Many developers alias this as `git lg` in their `.gitconfig`)

`tig` - a text-based interface for git that includes nice ASCII visualization. Very popular among command-line users. Clone from `https://github.com/jonas/tig`.

For polished diagrams:
Mermaid - Has become the de facto standard because:
- Built into GitHub markdown
- Integrated with many documentation tools
- Simple syntax
- Active development


There's also `git-sim` to visualise commands you might do [here](https://github.com/initialcommit-com/git-sim).

#### Example:
```
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "C"
    commit id: "D" tag: "master,origin/master"
    branch feature
    commit id: "E"
    commit id: "F" tag: "origin/feature"
    branch feature-new
    commit id: "E'"
    commit id: "F'"
    commit id: "G'"
    commit id: "H'"
    commit id: "I'" tag: "feature"
```
generates:
```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "C"
    commit id: "D" tag: "master,origin/master"
    branch feature
    commit id: "E"
    commit id: "F" tag: "origin/feature"
    branch feature-new
    commit id: "E'"
    commit id: "F'"
    commit id: "G'"
    commit id: "H'"
    commit id: "I'" tag: "feature"
```

## Reflog
Shows a history of HEAD.
```
<commit-hash> (branch-info) HEAD@{n}: <action>: <description>
```

Where `HEAD@{n}` is where HEAD was pointing n steps ago.
When you do a `git pull --rebase`, the reflog entries follow this pattern:
```
<commit-hash> HEAD@{n}: pull origin <branch> --rebase (<stage>): <action>
```

> **Pick:** "Take this commit and reapply it"
> * Sets your branches (B) commits aside
> * HEAD moves to tip of branch you're rebasing onto (A)
> * "replays" each commit one-by-one onto new base
> * Each replay creates a new commit hash, e.g., E -> E'

Now, you have a set of new commits
```
    ,E'-F'-G'-H'-I' < feature
   /
A-B-C-D             < master, origin/master
   \
    `-E-F           < origin/feature
```
and might get the warning 
```
Your branch and 'origin/conditional' have diverged,
```
Because E -> E' and F -> F'. You can (if working alone) do 
```
git push --force-with-lease origin conditional
```