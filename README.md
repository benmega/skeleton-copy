# skeleton-copy

A small Python script that makes an empty "skeleton" of a folder: it recreates the first-level subfolders of a source folder inside a new folder, without any of the files.

## Requirements

- Python 3 with `tkinter` (used for the folder-picker dialogs). The bundled PyCharm settings in `.idea/` point at a Python 3.10 interpreter.
- No other dependencies.

## Usage

```bash
python sMakeSkeletonCopy.py
```

The script then walks through three steps:

1. A folder-picker dialog asks for the folder to skeletonize (the source).
2. A second dialog asks for the destination folder.
3. The console asks for a name for the skeleton copy.

It creates `<destination>/<name>/` and, inside it, an empty folder for each first-level subfolder of the source, then prints `Success: Skeleton copy created at <path>`. If you cancel either dialog or enter an empty name, it prints a message and exits without creating anything. Any error while creating the folders is printed as `Error: Failed to create skeleton copy. ...`.

Things to know:

- Only the first level is copied. Files in the source, and folders nested below its immediate subfolders, are not recreated.
- If the source has no subfolders, nothing is created, but the script still prints the success message with the path it would have used.
- Folders that already exist in the destination are left as they are, so running it again with the same name does not fail or overwrite anything.

## Using it from Python

`sMakeSkeletonCopy.py` can be imported without opening any dialogs. The core function takes the three values directly and returns the path of the skeleton root it created:

```python
from sMakeSkeletonCopy import make_folder_skeleton_copy

make_folder_skeleton_copy(source_dir, target_dir, skeleton_name)
```

`run_skeleton_copy()` in the same file is the interactive version used when the script is run directly. Importing the module still needs `tkinter` to be available.

## Layout

- `sMakeSkeletonCopy.py`: the whole project, with `make_folder_skeleton_copy()` and `run_skeleton_copy()`.
- `.idea/`: PyCharm project settings.
