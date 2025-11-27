<div align="center">
  <h1>🖋️ VSCode LaTex Project Template</h1>
</div>

This repository provides a base scaffold for [LaTex](https://www.latex-project.org/) project edition using VSCode.

## 🔧 Setup
It leverages the [James-Yu/LaTeX-Workshop](https://github.com/James-Yu/LaTeX-Workshop) VSCode extension for autobuilding files on save while maitaining a clean workspace.

Install the recommended extensions and follow the [wiki](https://github.com/James-Yu/LaTeX-Workshop/wiki) instructions for your platform.

💡 You should have a build backend available on your `$PATH`

### MacOs
Tested with [MacTeX](https://www.tug.org/mactex/) as a build backend with the following addition in `.zshenv` to resolve the binary.

```bash
export PATH="/usr/local/texlive/<yyyy>/bin/universal-darwin:$PATH"
```

## 🏃 Usage
Save any main `.tex` file, the pdf output and archive will be present in a `build` folder in the file directory.
