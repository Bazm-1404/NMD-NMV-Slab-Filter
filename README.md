# NMD / NMV Slab Filter

A small desktop application for filtering slab data in comma-separated text files. Choose a numeric column, apply a threshold or range, and export either the selected column with column 0 or just column 0. The Tkinter interface displays processing progress and row counts.

## Features

- **Less Than:** keep rows where the selected value is strictly less than the maximum.
- **Between:** keep rows where the selected value is within the minimum and maximum, inclusive.
- Choose the field by its **zero-based column index** (column 0 is the first column).
- Export either column 0 plus the selected column and a header, or column 0 only without a header.
- Process large files incrementally with progress updates.
- Use the supplied Windows build, or run the Python source directly.

## Get started on Windows

### Run the packaged application

Download and extract [`NMD_NMV_Slab_Filter_Windows.zip`](NMD_NMV_Slab_Filter_Windows.zip). Keep the extracted folder intact and run `NMD_NMV_Slab_Filter.exe` from inside it. The executable relies on files shipped alongside it.

Alternatively, download and run [`NMD_NMV_Slab_Filter.exe`](NMD_NMV_Slab_Filter.exe) from this repository. If Windows or your organization's security software flags the executable, do not bypass those controls; ask your IT/security team to review it.

### Run from Python

Python 3.12 is used by the Windows build workflow. Tkinter is included with many Python installations; on Linux, you may need to install your distribution's Tkinter package.

```bash
python NMD_NMV_Slab_Filter.py
```

No third-party Python packages are needed to run the source application. To rebuild the Windows package, install PyInstaller and run:

```bash
python -m pip install --upgrade pyinstaller
pyinstaller --onedir --windowed --clean --noconfirm --name NMD_NMV_Slab_Filter NMD_NMV_Slab_Filter.py
```

The packaged application folder will be created under `dist/NMD_NMV_Slab_Filter`. The build workflow is also available under **Actions → Build Windows EXE**. See [README_SETUP.md](README_SETUP.md) for the repository's Windows build and artifact download instructions.

## How to use

1. Open the application and browse to an input `.txt` file.
2. Enter the **Field Index (0-based)** for the numeric value to test.
3. Choose **Less Than** or **Between**, then enter the required threshold value(s).
4. Choose an output format:
   - **Selected Index + Header** writes the first column and selected column, with their names from the input header.
   - **Index 0 Only (No Header)** writes only the first column, without a header.
5. Choose the output path (a suggested name is generated automatically) and click **START PROCESSING**.
6. Follow the progress bar and row counts. On completion, the application reports the output file location.

## Input file expectations

- The first line is always treated as a comma-separated header and is not filtered.
- Data rows are expected to be comma-separated, with the selected field containing a number.
- Rows with a missing selected field or a non-numeric selected value are skipped.
- The application splits fields on literal commas; it does not parse quoted CSV fields containing commas.
- The selected index must exist in the header. Index 0 is valid, but selecting index 0 means the same field is used as both the first and selected column in the two-column output.
- For **Between**, the minimum must not exceed the maximum. Both endpoints are included.
- The input and output paths must be different.

## Windows builds

The GitHub Actions workflow builds on pushes to `main` and can also be started manually. It creates a folder-based (`--onedir`) Windows application and uploads `NMD_NMV_Slab_Filter_Windows.zip` as an artifact retained for 14 days. Keep the extracted application folder together when running it.

## Repository contents

- `NMD_NMV_Slab_Filter.py` — application source.
- `NMD_NMV_Slab_Filter.exe` — Windows executable.
- `NMD_NMV_Slab_Filter_Windows.zip` — packaged Windows application.
- `README_SETUP.md` — detailed instructions for triggering and downloading the GitHub Actions build.
