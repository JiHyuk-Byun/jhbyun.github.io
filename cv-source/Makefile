# CV build. Requires XeLaTeX + fonts: Latin Modern Roman, Noto Sans CJK KR, FontAwesome (v4 otf).
#   make          -> build/cv_jihyuk_byun.pdf
#   make publish  -> copy to ../assets/pdf/CV_jhbyun<YYMMDD>.pdf and update links in the site
#   make clean
TEX   := cv_jihyuk_byun
DATE  := $(shell date +%y%m%d)
OUT   := CV_jhbyun$(DATE).pdf
SITE  := ..

.PHONY: all publish clean

all: build/$(TEX).pdf

build/$(TEX).pdf: $(TEX).tex
	mkdir -p build
	xelatex -interaction=nonstopmode -halt-on-error -output-directory=build $(TEX).tex

publish: build/$(TEX).pdf
	cp build/$(TEX).pdf $(SITE)/assets/pdf/$(OUT)
	perl -pi -e 's#/assets/pdf/CV_jhbyun\d+\.pdf#/assets/pdf/$(OUT)#g' $(SITE)/index.html $(SITE)/cv/index.html
	@echo "Published $(OUT). Old CV PDFs in assets/pdf can be removed with git rm."

clean:
	rm -rf build
