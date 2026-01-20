# Cinofix LaTeX Templates Analysis

**Repository**: https://github.com/Cinofix/latex-scientific-templates.git  
**Cloned**: 2026-01-14  
**Location**: `templates/cinofix-latex-templates/`

## Overview

This repository contains three LaTeX template types used at Ca' Foscari University of Venice:
1. **Assignment Report Template** - For course assignments
2. **Presentation Template** - Beamer-based slides
3. **Thesis Template** - Full academic thesis structure

## Template Analysis

### 1. Assignment Report Template
**Location**: `assignment_report_template/`

**Structure**:
- `advancedAl_setup.tex` - Setup file with:
  - Custom image commands (`\image`, `\imageLabel`)
  - Title page with university logo
  - Header/footer styling (fancyhdr)
  - List styling (diamond/bullet/circle)
  - Code listings configuration (listings package)
- `advancedAl_rep3.tex` - Main report file
- `unive.png` - University logo

**Features**:
- University-branded title page
- Custom image insertion commands
- Professional code listings
- Table of contents
- Page numbering with "X di Y" format

**Use Case**: Course assignments, lab reports, technical documentation

### 2. Presentation Template
**Location**: `presentation_template/`

**Structure**:
- `main.tex` - Beamer presentation
- `ru.sty` - Custom Beamer style file
- Custom header backgrounds (`ca_background_light.pdf`, `ca_header*.pdf`)
- Image assets in `img/`

**Features**:
- Beamer document class (LaTeX presentation)
- University branding (Ca' Foscari)
- Custom style file for consistent theming
- Section-based navigation
- Image-heavy presentation support

**Use Case**: Academic presentations, thesis defenses, conference talks

### 3. Thesis Template
**Location**: `thesis_template/`

**Structure**:
- `main.tex` - Main thesis document
- `Impostazioni.tex` - Settings/configuration (packages, commands)
- `Copertina.tex` - Cover page
- Chapter files: `introduction.tex`, `UnsupervisedLearning.tex`, `conclusions.tex`
- `bibliography.bib` - Bibliography support
- Extensive image assets in `img/`

**Features**:
- Full academic thesis structure (report class)
- Multi-chapter organization
- Bibliography support (natbib)
- Algorithm pseudocode support
- Custom mathematical notation
- Professional typography
- Two-sided printing support

**Use Case**: Master's/PhD theses, long-form academic documents

## Comparison with WAFT Templates

### Existing WAFT LaTeX Templates:
1. **LaTeX Cookbook** (`latex_cookbook.py`)
   - Uses `acp.cls` class file
   - LuaLaTeX compilation
   - General-purpose academic document
   - KOMA-Script based

2. **Field Guide** (WeasyPrint-based, LaTeX-inspired)
   - HTML/CSS generation
   - Not true LaTeX

3. **Academic Paper** (arXiv style)
   - HTML/CSS based
   - Not true LaTeX

### Key Differences:

| Feature | Cinofix Templates | WAFT LaTeX Cookbook |
|---------|------------------|---------------------|
| **Document Types** | Assignment, Presentation, Thesis | General academic |
| **Compilation** | pdflatex/xelatex | LuaLaTeX |
| **Class File** | Standard classes (report, beamer) | Custom acp.cls |
| **University Branding** | Ca' Foscari specific | Generic |
| **Presentation Support** | ✅ Beamer | ❌ None |
| **Thesis Structure** | ✅ Full multi-chapter | ❌ Single document |
| **Assignment Reports** | ✅ Course-specific | ❌ None |

## Integration Opportunities

### 1. **Beamer Presentation Template** ⭐ HIGH VALUE
**Why**: WAFT currently has NO presentation template
**Integration**: Create `src/waft/templates/beamer_presentation.py`
**Use Case**: Generate presentation slides from evolution reports or markdown

### 2. **Thesis Template** ⭐ MEDIUM VALUE
**Why**: More structured than LaTeX Cookbook for long documents
**Integration**: Create `src/waft/templates/thesis.py`
**Use Case**: Long-form academic documents, research papers

### 3. **Assignment Report Template** ⭐ LOW VALUE
**Why**: Very university-specific, less general-purpose
**Integration**: Could adapt for general report template
**Use Case**: Technical reports, lab notes

## Recommended Integration Plan

### Phase 1: Beamer Presentation Template (Priority 1)
1. Create `src/waft/templates/beamer_presentation.py`
2. Extract reusable Beamer styling from `ru.sty`
3. Create generic version (remove Ca' Foscari branding)
4. Integrate into `evolve_another_template.py`
5. Support markdown → Beamer conversion

### Phase 2: Thesis Template (Priority 2)
1. Create `src/waft/templates/thesis.py`
2. Extract multi-chapter structure
3. Create generic settings file
4. Support chapter organization from markdown
5. Integrate bibliography support

### Phase 3: Assignment Report (Priority 3)
1. Adapt assignment template for general reports
2. Extract useful commands (image insertion, code listings)
3. Create generic report template

## Technical Considerations

### Compilation Requirements
- **Beamer**: Requires pdflatex or xelatex (standard)
- **Thesis**: Requires pdflatex (standard)
- **Assignment**: Requires pdflatex (standard)

**Note**: These use standard LaTeX, not LuaLaTeX like LaTeX Cookbook

### Dependencies
- Standard LaTeX packages (available in most distributions)
- Beamer class (standard)
- natbib (for bibliography)
- listings (for code)
- tikz (for graphics)

### File Structure
```
templates/cinofix-latex-templates/
├── assignment_report_template/
├── presentation_template/
└── thesis_template/
```

## Next Steps

1. ✅ Clone repository (DONE)
2. ⏳ Analyze templates (DONE)
3. ⏳ Create integration plan (DONE)
4. ⏳ Implement Beamer template (PENDING)
5. ⏳ Test with WAFT evolution data (PENDING)
6. ⏳ Update work effort WE-260112-z88r (PENDING)

## References

- Repository: https://github.com/Cinofix/latex-scientific-templates
- WAFT Template System: `src/waft/templates/`
- Template Evolution Work Effort: `_work_efforts/WE-260112-z88r_evolution_report_template_evolution_system/`
- Integration Script: `scripts/evolve_another_template.py`
