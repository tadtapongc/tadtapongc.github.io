# Resume

| File | What it is |
|---|---|
| `resume.tex` | Source for both versions. Edit this one. |
| `resume.pdf` | Main version, no photo. Linked from the website. |
| `resume-photo.tex` | Builds the photo version (for Thai applications) from `resume.tex`. |
| `resume-photo.pdf` | Photo version. |
| `photo-formal.jpg` | Photo used in the photo version. |

## Rebuild (from this folder)

Tectonic is installed at `%USERPROFILE%\tools\tectonic\tectonic.exe`.

```powershell
& "$HOME\tools\tectonic\tectonic.exe" resume.tex
& "$HOME\tools\tectonic\tectonic.exe" resume-photo.tex
```

Check that both PDFs are still one page.
