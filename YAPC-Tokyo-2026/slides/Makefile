# deck.md is the source of truth. Edit it directly or through `make preview`.

PEITHO ?= peitho
PORT ?= 8787

.PHONY: build lint preview present check

build:
	$(PEITHO) build

lint:
	$(PEITHO) lint

preview:
	$(PEITHO) preview --port $(PORT) --no-open

present:
	$(PEITHO) present

check: build lint
