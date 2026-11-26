# Subspace Club

A browser game for a Linear Algebra course. You work the door of an exclusive club, deciding which sets of vectors are real **vector subspaces**, then use the ones you let in to crack a vault with **linear combinations**.

**Play it here:** https://subspace-club.vercel.app/

## How to play

1. **At the door.** Each guest is a set of vectors in the vector space ℝ², such as `y = 2x` or `x² + y² ≤ 1`. Let it in only if it passes all three subspace tests:
   - **Zero:** it contains the vector (0, 0).
   - **Add:** adding two members stays inside the set.
   - **Scale:** multiplying a member by any number stays inside the set.

   If you reject a guest, you must name the test it fails. The game then shows a concrete counterexample.
2. **In the vault.** Every real subspace you admit gives you a tool vector. Type multipliers `a` and `b` (whole numbers, decimals or fractions like `3/2`) so that `a·v₁ + b·v₂` lands on the ★.
3. **The trap.** Some vaults are impossible because both tools lie on the same line. Then press **No way in**.

Coins buy X-rays, hints and extra hearts. Every floor is randomly generated, so no two runs are the same. There are 10 floors, and there is a secret somewhere in the building.

## Topics covered

- Vectors and scalar multiplication
- Vector spaces and subspaces (zero, closure under addition, closure under scaling)
- Linear combinations and span
- Linear dependence and independence (non-trivial solutions)

## Run it locally

The whole game is a single file with no build step and no dependencies.

**Option 1: open the file**
1. Download or clone this repo.
2. Double-click `index.html`. It opens in your browser.

**Option 2: local server** (if your browser blocks something when opening the file directly)
```bash
git clone https://github.com/YOUR-USERNAME/subspace-club.git
cd subspace-club
python3 -m http.server 8000
```
Then open http://localhost:8000.

**Option 3: VS Code**
Install the *Live Server* extension, right-click `index.html`, and choose **Open with Live Server**.

The page loads two fonts (Alfa Slab One and Archivo) from Google Fonts, so it needs an internet connection to look exactly as designed. It still works offline with fallback fonts.

