# Contributing to AfterLivie

We use trunk-based development. `main` is the only integration branch.

```sh
git fetch origin main
git switch -c fix-comment-wrap origin/main
nix develop
```

1. Make one small change that leaves `main` working. Aim to merge within a day
   and keep unfinished behaviour switched off.
2. Run the checks that CI runs:

   ```sh
   just fmt-check
   just clippy
   just test
   swift build --package-path apps/macos
   ```

   Use synthetic comments and media in fixtures, never a real archive.
3. Open a pull request with the reason, how you checked it and what remains.
4. Wait for CI and the secret scan, then squash-merge and delete the branch.

If `main` breaks, fix it or revert the change first.
