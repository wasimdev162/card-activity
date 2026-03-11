# Git Project Management Skills Assessment — Steps

## Objective
Integrate work from a feature branch into `master`, resolve conflicts, and verify merge integrity.

## 1) Inspect repository and branch state
```bash
git status --short --branch
git branch -a -vv
git log --oneline --decorate --graph --all -n 25
```

## 2) Switch to `master` and start integration
```bash
git checkout master
git merge new
```

If conflicts appear, Git will mark files as `UU` in status output.

## 3) Resolve merge conflicts
Conflicts were resolved in:
- `src/constants/assets.ts`
- `src/constants/mainnet.ts`

Resolution approach used:
- Preserve relevant changes from both branches.
- Remove all conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
- Ensure exports remain valid and consistent.

## 4) Validate conflict cleanup
```bash
git status --short --branch
```

Optional marker check:
```bash
grep -R "<<<<<<<\|=======\|>>>>>>>" src
```

## 5) Finalize merge commit
```bash
git add src/constants/assets.ts src/constants/mainnet.ts
git commit -m "Merge branch 'new' into master"
```

## 6) Verify final history
```bash
git status --short --branch
git log --oneline --decorate --graph -n 12
```

Expected result:
- `master` contains a merge commit including `new` branch work.
- Working tree is clean.

## 7) Build sanity check (optional)
```bash
npm run build
```

In this run, build failed with:
- `react-app-rewired: command not found`

Likely fix:
```bash
npm install
npm run build
```
