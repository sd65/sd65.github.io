SHELL := /bin/bash

MAKEFILE_DIR := $(abspath $(dir $(lastword $(MAKEFILE_LIST))))
TEMPLATE := $(MAKEFILE_DIR)/template/letter.tex

# Letters are private and live outside this repository by default.
# Point LETTER_DIR at a private directory to compile a letter stored elsewhere.
LETTER_DIR ?= $(MAKEFILE_DIR)/letters
override LETTER_DIR := $(abspath $(LETTER_DIR))
NAME ?= application
LETTER ?= $(LETTER_DIR)/$(NAME).tex
PDF := $(LETTER:.tex=.pdf)

DOCKER_IMAGE_NAME ?= latex
DOCKER_RUN := docker run --rm -i \
	-v "$(LETTER_DIR)":/letters \
	-w /letters \
	$(DOCKER_IMAGE_NAME)

OPEN ?= open

.PHONY: all build new open clean prepare help

all: build

build:
	@test -f "$(LETTER)" || { \
		echo "Letter not found: $(LETTER)"; \
		echo "Create one with: make new NAME=$(NAME)"; \
		exit 1; \
	}
	$(DOCKER_RUN) xelatex -interaction=nonstopmode -halt-on-error -file-line-error "$(notdir $(LETTER))"
	$(DOCKER_RUN) xelatex -interaction=nonstopmode -halt-on-error -file-line-error "$(notdir $(LETTER))"

new:
	@test -n "$(NAME)" || { echo "Usage: make new NAME=company"; exit 1; }
	@mkdir -p "$(LETTER_DIR)"
	@test ! -e "$(LETTER_DIR)/$(NAME).tex" || { echo "Already exists: $(LETTER_DIR)/$(NAME).tex"; exit 1; }
	cp "$(TEMPLATE)" "$(LETTER_DIR)/$(NAME).tex"
	@echo "Created $(LETTER_DIR)/$(NAME).tex"
	@echo "Edit it, then run: make build NAME=$(NAME)"

open:
	@test -f "$(PDF)" || { echo "PDF not found: $(PDF)"; exit 1; }
	$(OPEN) "$(PDF)"

clean:
	rm -f "$(LETTER_DIR)"/*.aux "$(LETTER_DIR)"/*.log \
		"$(LETTER_DIR)"/*.out "$(LETTER_DIR)"/*.synctex.gz

prepare:
	$(MAKE) -C $(MAKEFILE_DIR)/../CV prepare

help:
	@echo "make new NAME=company    Create letters/company.tex from the template"
	@echo "make build NAME=company  Compile letters/company.pdf"
	@echo "make open NAME=company   Open the PDF"
	@echo "make clean               Remove LaTeX auxiliary files"
	@echo ""
	@echo "Letter directory: $(LETTER_DIR)"
