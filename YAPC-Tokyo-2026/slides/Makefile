# Slides are hand-authored from ../speaker-notes.md by an agent following
# .claude/skills/notes-to-slides/SKILL.md. Nothing here generates deck.md.

PEITHO ?= peitho
PORT ?= 8787
NOTES := ../speaker-notes.md
TOOLS := ../../tools

.PHONY: build lint preview coverage sections check

build:
	$(PEITHO) build

lint:
	$(PEITHO) lint

preview:
	$(PEITHO) preview --port $(PORT) --no-open

coverage:
	python3 $(TOOLS)/notes_coverage.py $(NOTES) deck.md

sections:
	python3 $(TOOLS)/split_notes.py $(NOTES)

check: build lint coverage
