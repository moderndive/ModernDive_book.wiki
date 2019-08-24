Copied from corresponding Google Doc (only the first part):

# 1. Final cosmetic edits and checks:

## a) Formatting
- [x] Borders of all histograms should be white, making the binning structure easier to read.
- [x] Use `computer font` for all computing concepts: `function()`, `data_frame`, `variable_names`, `package_name`.
- [x] Maybe? Consider using *bold* only for statistical concepts?
- [x] Remove all `&`, `%`, and `_` in `fig.cap` for R chunk options since they break PDF build
- [x] Ensure no code exceeds 80 characters. While HTML code block outputs tolerate >80, PDF code block outputs do not.
- [x] Ensure `skimr::skim()` code is not actually run, but all calls and outputs are hard-coded (with `hist` preview removed and `---` output cut down to 80 characters), since this will break all `knitr::kable()` code for rest of book.

## b) References
- [x] Search for all broken references (search for @ref and ?? in html output)
- [x] Maintain Chapter/Section/Subsection naming consistency
- [x] As much as feasible, ensure index is up-to-date by adding `\index{<term>}` tags
- [x] Ensure all Figures & Tables are referenced.

## c) Dataset management
- [x] Remove all `load()` calls if possible
- [x] Ensure all CSV’s are loaded from moderndive.com and not other sites (our personal sites for example). See `index.Rmd`, `set-options` R chunk, copy all needed csv files to `docs/`
- [x] Create bit.ly links for all linked Google Docs

## d) Spell check
- [x] Do it in RStudio.
- [ ] Scan over all changed content to make sure grammar is correct.

## e) R Scripts: Make sure docs/scripts folder contains the appropriate scripts
- [x] Can be built using `source(“purl.R”)`
- [x] If time allows, go over all code blocks and ensure that `purl = FALSE` is set for all code chunks we don't want shared.
- [x] Requires the book published to moderndive.com to have links to moderndive.com/scripts
- [ ] Development version should link to moderndive.netlify.com/scripts since code may be updated in development causing problems if someone on moderndive.com is trying to look over all the code for what is there

## f) ETC
- [x] Ensure only Shutterstock licensed photos/images are used.
- [x] Delete contents of `rds/` and rebuild all `.rds` files in case any got stale. 

## g) Final steps
- [x] Update all R packages before one final build
- [x] Change `.travis.yml` so that `infer` and `moderndive` packages are NOT GitHub development `.9000` versions but rather CRAN versions.
- [x] Relatedly, ensure `moderndive` package on CRAN is updated around same time as moderndive book version bump.
- [x] Build PDF version



# 2. Switch from dev to release version on GitHub:

## a) Create new GitHub branch
Create `dev-to-release-vX.X.X` branch to be used for pull request. See example [commit on GitHub](https://github.com/moderndive/moderndive_book/pull/55/files).

## b) Edit index.Rmd

### At the top
- [x] YAML: Change `r format(Sys.time(), '%B %d, %Y')` to release date of form “January 1, 1970”
- [x] Remove “development branch” version warning block

### set-options R chunk
- Current version information:
  - [x] Remove .9000 and bump version number
  - [x] Set date to release date: replace `format(Sys.time(), '%B %d, %Y')` with date of form “January 1, 1970”
- Latest release information:
  - [x] Update to release values
- CRAN packages needed:
  - [x] If possible, use CRAN versions
  - [x] Periodically: Do a search for use of all packages and remove those no longer used
- GitHub packages needed:
  - [x] Ensure they are installed from master branch. For ex, don’t do: `devtools::install_github("moderndive/moderndive", ref = "version_bump")`
  - [x] Jump to .travis.yml -> r_github_packages -> remove @commit_number. For ex, don’t do: `andrewpbray/infer@83451d0caaa54eeb7f582d5889a6ec1597cd805e`

### Section 1.4 “About this book”
- [x] Latest published version: ensure info is correct
- [x] Previous versions: Add previous version info
- Add previous version to `previous_version/` folder. Steps:
  - [x] Go to `previous_versions/` and add new subfolder for soon-to-be previous version
  - [x] Go to GitHub releases pages and download .zip of source code of soon-to-be previous version
  - In `index.Rmd`
    - [x] Uncomment notice about this being an out-of-date version
    - [x] Ensure comment is surrounded by `***` to highlight this note
  - [x] Build book
  - [x] Copy contents of `docs/` folder to the new subfolder in `previous_version/`

## c) Edit other files:
- [x] All Chapter .Rmd files: Remove all install_github() package installations
- [x] NEWS.md: Update with all significant changes from this TODO
- [x] `.gitignore`: Remove `bib/packages.bib`



# 3. Publish release

- [x] Merge `dev-to-release-vX.X.X` branch into `master`
- [ ] Merge `master` into `release` via PR (trick to remember: right into left). Or consider doing [this](https://github.com/githubteacher/github-for-developers-sept-2015/issues/648)?
- [ ] Rebuild `release/docs` and commit. You might need to remove `docs/` from `.gitignore` to be able to commit to release branch
- [ ] Tag release on GitHub



# 4. Revert back to dev version on GitHub:

## a) Create new GitHub branch
Create `release-to-dev` branch to be used for pull request. See [example commit](https://github.com/moderndive/moderndive_book/pull/56/files) on GitHub to revert back to devel version by undoing all changes to:

## b) Edit index.Rmd

### At the top
- [ ] YAML: Change release date back to `r format(Sys.time(), '%B %d, %Y')`
- [ ] Return “development branch” version warning block

### set-options R chunk
- Current version information:
  - [ ] Add .9000 to version number
  - [ ] Set date to `r format(Sys.time(), '%B %d, %Y')`
  
## c) Edit other files:
- [ ] NEWS.md: Add section for new dev version
- [ ] Add `bib/packages.bib` to `.gitignore`
- [ ] Revert `.travis.yml` so that `infer` and `moderndive` packages are github dev versions