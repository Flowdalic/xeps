.PHONY: all clean distclean

TEX_SRCS := $(wildcard *.tex)

# latexmk tracks all dependencies and reruns as needed, so always invoke it.
all:
	latexmk -pdf -interaction=nonstopmode -halt-on-error $(TEX_SRCS)

clean:
	latexmk -c $(TEX_SRCS)

distclean:
	latexmk -C $(TEX_SRCS)
