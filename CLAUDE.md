# CLAUDE.md

## Project
A small learning lab. The current goal is the **Photo Renamer** described in [BRIEF.md](BRIEF.md). BRIEF.md is the source of truth for scope: rename each `.jpg` in a folder to `YYYY-MM-DD-original-name.jpg` using the date the photo was taken, and leave files that already match that pattern unchanged. Respect its non-goals: no sorting into folders, no file types other than `.jpg`.

## Layout
- `BRIEF.md`: product brief (user, problem, smallest useful version, acceptance criteria, non-goals)
- `index.html`: static "Hello, Builder" page. It is unrelated to the Photo Renamer.
- `requirements.txt`: pinned Python dependencies (fastapi, uvicorn, pydantic, httpx, pytest and their dependencies)
- `.venv/`: local Python 3.15.2 virtualenv (not tracked)

There is no source code, no tests and no README yet.

## Environment and commands
Windows 11, Git Bash. These are the standard commands for this setup, not taken from any script in the repo.

```bash
source .venv/Scripts/activate          # activate the venv
pip install -r requirements.txt        # install dependencies
pytest                                 # run tests
uvicorn <module>:app --reload          # run a FastAPI app, once one exists
```

To view the static page, open `index.html` in a browser.

## Notes
- The brief needs the date the photo was taken (EXIF `DateTimeOriginal`). No EXIF library is in `requirements.txt` yet, so add one (for example Pillow) and pin it.
- The brief doesn't say what to do when a photo has no EXIF date. Ask the user before choosing a behaviour.
- Renaming is destructive. Keep it idempotent by skipping names that already start with `YYYY-MM-DD-` (regex `^\d{4}-\d{2}-\d{2}-`). Test against temporary copies, never the user's real photos.
- There is no `.gitignore`. Add one covering `.venv/` and `__pycache__/` before the first commit.
- The local branch is `master`, but the main branch for PRs is `main`.
