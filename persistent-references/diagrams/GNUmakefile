.DELETE_ON_ERROR:
.DEFAULT_GOAL := diagrams

PUML_SOURCES := $(sort $(wildcard *.puml))
SVG_FILES := $(PUML_SOURCES:.puml=.svg)

.PHONY: diagrams clean
diagrams: $(SVG_FILES)

%.svg: %.puml
	plantuml -tsvg $<

clean:
	rm -f $(SVG_FILES) *.eps *.pdf
