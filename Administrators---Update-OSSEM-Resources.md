## Update OSSEM Submodules

```
git submodule update --init --recursive
git submodule update --remote --merge
```

## Run OSSEM Converter Script

```
cd resources/scripts 
python3 ossem_converter2.py
```

## Run Jupyter Book

```
cd ../../
jupyter-book build docs
```

## Update GitHub Pages to update Website

```
ghp-import -n -p -c ossemproject.com -f docs/_build/html
```
