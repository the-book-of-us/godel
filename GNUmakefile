.DEFAULT_GOAL := open
OPEN ?= xdg-open

.PHONY: pdf open-pdf open
pdf: gödel.pdf
	$(OPEN) "$<"

open open-pdf: pdf


.PHONY: db
db: ; @cat -- README.md
