# Build the CV from cv.tex + sections/*.tex + ../_bibliography/papers.bib
#
#   make           build cv.pdf
#   make watch     rebuild on every save (Ctrl-C to stop)
#   make publish   build, then copy to ../assets/pdf/CV.pdf (the file the website links to)
#   make clean     remove LaTeX intermediate files (keeps cv.pdf)
#   make distclean remove intermediates and cv.pdf

MAIN    := cv
PDF     := $(MAIN).pdf
SITEPDF := ../assets/pdf/CV.pdf
SOURCES := $(MAIN).tex $(wildcard sections/*.tex) ../_bibliography/papers.bib
LATEXMK := latexmk -pdf -interaction=nonstopmode -halt-on-error

.PHONY: all watch publish clean distclean

all: $(PDF)

$(PDF): $(SOURCES)
	$(LATEXMK) $(MAIN).tex
	@touch $@  # latexmk skips unchanged content; keep make's timestamps in sync

watch:
	$(LATEXMK) -pvc -view=none $(MAIN).tex

publish: $(PDF)
	cp $(PDF) $(SITEPDF)
	@echo "Copied $(PDF) -> $(SITEPDF)"

clean:
	latexmk -c $(MAIN).tex

distclean:
	latexmk -C $(MAIN).tex
