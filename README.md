# Banking Mastery — SBI Promotion 2026–27

Interactive quiz and revision platform built from the official 767-page
Scale II → Scale III promotion capsule.

This folder is the **built website**. It is plain static files — no server,
no database, no build step needed to host it.

## Publish it on GitHub Pages (free, permanent, public)

1. Create a free account at https://github.com and sign in.
2. Create a new **public** repository. Name it anything, e.g. `banking-mastery`.
   Do **not** tick "Add a README".
3. In this folder run the two commands GitHub shows you, which are:

       git remote add origin https://github.com/YOUR-USERNAME/banking-mastery.git
       git push -u origin main

   Git will ask to sign in to GitHub the first time — approve it in the browser.
4. On GitHub open the repository → **Settings** → **Pages**.
   Under "Build and deployment", set **Source: Deploy from a branch**,
   **Branch: main**, **Folder: / (root)**. Press Save.
5. Wait about a minute. The public link appears at the top of that page:

       https://YOUR-USERNAME.github.io/banking-mastery/

That link is public, permanent and works on any phone.

## Updating later

Replace the files in this folder with a fresh build, then:

    git add -A
    git commit -m "More questions"
    git push

The live site updates in under a minute. **Nobody loses their progress** —
scores, mistakes and the revision schedule live in the learner's own browser,
under keys that never change.

<!-- build 1797768433 -->
