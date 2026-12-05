# Resume Tracker

My resume, written in LaTeX and version-controlled like code. Every update is put through a PR process, verified by CI, and saved as a versioned release.

**To update the resume:**

1. Checkout to a new feature branch, edit `resume.tex`, and raise a PR to `main`.
   ```sh
   git checkout -b add-new-experience
   ````
2. CI compiles the resume, fails if it's more than 1 page, and attaches the PDF to the run.
3. Double check the PDF, then merge the PR.
4. Checkout to `main`, tag the new version, and push the tag.
   Pushing a `vX.Y.Z` tag starts CI, which builds the PDF and attaches `resume.pdf` to a new GitHub Release.
   ```sh
   git checkout main
   git pull
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```

## Requirements

A TeX distribution that includes `latexmk` and `pdflatex`.

### macOS

Install MacTeX with [Homebrew](https://brew.sh):

```sh
brew install --cask mactex-no-gui   # ~5 GB, LaTeX tools only
# or: brew install --cask mactex    # same, plus GUI apps like TeXShop
```

Or download the installer from <https://tug.org/mactex/>.

Open a **new** terminal after installing so `/Library/TeX/texbin` is on your `PATH`.

### Windows

Install **TeX Live** using `install-tl-windows.exe` from <https://tug.org/texlive/acquire-netinstall.html>.
It includes Perl, which `latexmk` needs.

> If you use MiKTeX instead, you also need Perl (e.g. [Strawberry Perl](https://strawberryperl.com)) for `latexmk` to run.

Open a **new** terminal (PowerShell) after installing so the TeX tools are on your `PATH`.

### Verify the install

Run this on either OS. Each command should print a version:

```sh
latexmk -v
pdflatex --version
```

If you get `command not found` or `not recognized`, restart your terminal. If that doesn't fix it, check that the TeX `bin` folder is on your `PATH`:
- macOS: `/Library/TeX/texbin`
- Windows: `C:\texlive\<year>\bin\windows`

## Build

Settings live in `.latexmkrc`, so you don't need any flags. The output is `build/resume.pdf`.

```sh
latexmk        # build once
latexmk -pvc   # rebuild on every save
```

## Check page count

CI fails the PR if the resume is more than 1 page. To check locally:

```sh
grep "Output written" build/resume.log            # macOS
Select-String "Output written" build/resume.log   # Windows (PowerShell)
# Output written on build/resume.pdf (1 page, ...)
```

## Clean up

```sh
latexmk -c   # delete build files, keep the PDF
latexmk -C   # delete build files and the PDF
```
