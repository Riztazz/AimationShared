# AimationShared

The golden link bytes of AImation's phone link: the files both sides test against. No code and no CI live here.
`phone-link/README.md` is the link's spec: every file, every field and its value, and the rules below.

- **Remote** `https://github.com/Riztazz/AimationShared.git`, public. Checked out on the lead's PC at
  `projs/AimationProtocol` (the folder name differs from the repository's), beside `projs/AimationStudio` and
  `projs/AimationCamera`.
- **A submodule** at `fixtures/shared` in AImation and at `shared` in AimationCamera. Each pins a commit.
- **Wire is the tracker**: repository `AImation`, design 451, milestone `PHONE-APP`, issues titled `[Shared]`.

## Rules

- **Every file keeps its bytes**: `.gitattributes` holds `* -text`.
- **A byte layout or a required field changes: raise `phone-link/PROTOCOL`.** A new optional field or a new example
  file does not.
- **One seat changes the bytes and both pins**, in order: this repository, then AImation, then AimationCamera. The
  `phone-app` skill in AImation gives the steps.
- **`main` is closed.** Work on `seat/<issue>`; a seat pushes its branch without asking. A merge to `main` waits for
  the lead. A pin points only at a pushed commit.
- **Nothing personal in a file**: the repository is public. No real device name, no address, no key.
- **Commits**: subject only, naming the Wire issue. Authored by the lead alone: no `Co-Authored-By`, no footer.
