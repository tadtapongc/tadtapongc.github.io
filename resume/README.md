# Resume

| File | What it is |
|---|---|
| `resume.tex` | Source for both versions. Edit this one. |
| `resume.pdf` | Main version, no photo. Linked from the website. |
| `resume-photo.tex` | Builds the photo version (for Thai applications) from `resume.tex`. |
| `resume-photo.pdf` | Photo version. |
| `photo-formal.jpg` | Photo used in the photo version. |
| `resume-automation.tex` | Automation-focused version (AI & automation / digital transformation roles). Separate content from `resume.tex`; edit it on its own. |
| `resume-automation.pdf` | Automation version. |
| `resume-automation-photo.tex` | Builds the photo version of the automation resume from `resume-automation.tex`. |
| `resume-automation-photo.pdf` | Automation version with photo. |

## Rebuild (from this folder)

Tectonic is installed at `%USERPROFILE%\tools\tectonic\tectonic.exe`.

```powershell
& "$HOME\tools\tectonic\tectonic.exe" resume.tex
& "$HOME\tools\tectonic\tectonic.exe" resume-photo.tex
& "$HOME\tools\tectonic\tectonic.exe" resume-automation.tex
& "$HOME\tools\tectonic\tectonic.exe" resume-automation-photo.tex
```

Check that every PDF is still one page.
