FILE := CV_Syl-Doignon
PDF := $(FILE).pdf
THUMB := $(FILE).thumbnail.png
VARIANT := security

DOCKER_IMAGE_NAME := latex
DOCKER_RUN := docker run --rm -i -v "$(PWD)":/data -w /data/profiles $(DOCKER_IMAGE_NAME)

.PHONY: all build variant clean thumbnail watch prepare

all: build

build: profiles/public.tex content/experience.tex template/customHead.inc.tex
	$(DOCKER_RUN) xelatex -jobname=$(FILE) -output-directory=/data public.tex

variant: profiles/$(VARIANT).tex content/experience.tex template/customHead.inc.tex
	$(DOCKER_RUN) xelatex -interaction=nonstopmode $(VARIANT).tex

clean:
	rm -f $(FILE).log $(FILE).out $(FILE).aux
	rm -f profiles/*.log profiles/*.out profiles/*.aux

thumbnail:
	docker run --rm -i -v "$(PWD)":/data $(DOCKER_IMAGE_NAME) evince-thumbnailer --size=500 $(PDF) $(THUMB)

watch:
	fswatch -o profiles/public.tex template/customHead.inc.tex | \
		xargs -n1 -I{} sh -c '$(MAKE) build && open $(PDF)'

prepare:
	docker build -t $(DOCKER_IMAGE_NAME) .
