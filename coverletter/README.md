# Cover letters

LaTeX tooling for cover letters. The letters themselves are private and are **not** stored in this repository: the default `letters/` directory is ignored by git.

## Requirements

- Docker.
- The `latex` image used by the CV. Build it once from the repository root with:

  ```sh
  make -C coverletter prepare
  ```

  This runs `make -C ../CV prepare`, which builds `../CV/Dockerfile`.

- `open` on macOS. On Linux, pass `OPEN=xdg-open`.

## Usage

Run the commands below from this directory, or prefix them with `make -C coverletter` from the repository root.

Create a letter from the template:

```sh
make new NAME=company
```

Edit `letters/company.tex`, then compile it:

```sh
make build NAME=company
```

The PDF is written next to the source: `letters/company.pdf`. Open it with:

```sh
make open NAME=company
```

To compile a letter stored outside this repository, set `LETTER_DIR`:

```sh
make build \
  LETTER_DIR="$HOME/private/coverletters" \
  NAME=company
```

`LETTER_DIR` is mounted into the container; the source file must live directly inside it.

## Layout

- A4, 11 pt, Latin Modern Sans, matching the CV.
- Same palette as the CV: light `splashedwhite` background, `#F23333` accent, `#737373` contact text.
- Compact header with right-aligned contact lines and grey icons; no location icon. There is no recipient address block: the letter starts with the subject and date on one line, then the salutation.
- The template exposes simple macros for the sender, recipient (used in the salutation), role, date, subject and salutation.
- The body is ordinary LaTeX. Keep paragraphs short and use `--` for an en dash.
- For a two-page letter, start the second page with `\newpage\continuationheader` so the reader keeps the name and subject in view.

## Privacy

- `letters/` is ignored by git.
- Generated PDFs and LaTeX auxiliary files are ignored as well.
- Do not put real letters, employer names or application details in the template, README or commits.
- Keep the source of each letter in a private directory and compile it from there.
- A generated PDF can be copied into the ignored `letters/` directory for a native preview without being committed.
