# 📄 AKAD Thesis Template

LaTeX template for academic theses at **AKAD University**.  
This repository provides a structured and ready-to-use setup for writing:

- Bachelor theses  
- Master theses  

The template follows the official **AKAD guidelines** and is preconfigured for the **German language**.

---

## 📁 Project Structure

```
.
├── content/           # Main content (chapters)
│   ├── einleitung.tex
│   ├── grundlagen.tex
│   ├── hauptteil.tex
│   └── schluss.tex
│
├── preamble/          # Custom commands and LaTeX setup
│   └── commands.tex
│
├── resources/         # Images, PDFs, and other assets
│
├── literatur.bib      # Bibliography (BibTeX)
├── einstellungen.tex  # User configuration
├── vorlage.tex        # Main LaTeX file
└── README.md
```

---

## 🚀 Getting Started

### 1. Requirements

Make sure you have a LaTeX distribution installed:

- TeX Live (Linux)  
- MiKTeX (Windows)  
- MacTeX (macOS)  

Required tools:

- `pdflatex`  
- `biber`  
- `makeglossaries`  

---

### 2. Build the Document

```bash
pdflatex --shell-escape vorlage
biber vorlage
makeglossaries vorlage
pdflatex --shell-escape vorlage
pdflatex --shell-escape vorlage
```

---

## ⚙️ Configuration

All important settings can be adjusted in:

```
einstellungen.tex
```

Here you can configure:

- Author name  
- Title of the thesis  
- Study program  
- University details  
- Language settings  

---

## 📝 Writing Your Thesis

- Edit chapter files in `content/`  
- Add references in `literatur.bib`  
- Store images in `resources/`  
- Use custom commands from `preamble/commands.tex`  

---

## 📚 Bibliography

This template uses **BibTeX/Biber**.

Example entry:

```bibtex
@book{example,
  author = {Max Mustermann},
  title = {Example Book},
  year = {2024}
}
```

---

## 🧩 Customization

You can easily extend the template:

- Add new chapters in `content/`  
- Define macros in `preamble/commands.tex`  
- Adjust layout using KOMA-Script options  
- Integrate packages for advanced features  

---

## 📌 Notes

- Ensure compliance with **AKAD University guidelines** before submission  
- Some formatting rules may vary depending on your supervisor  

---

## 🤝 Contributing

Feel free to open issues or submit pull requests to improve the template.
