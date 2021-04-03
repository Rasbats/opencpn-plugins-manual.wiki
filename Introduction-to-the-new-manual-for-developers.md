A small team is working on updating the OpenCPN manual. I am working on the Plugins manual. 

A demo version is available here:
[https://rasbats.github.io/opencpn-plugins-manual/opencpn-plugins-manual/0.1/index.html](https://rasbats.github.io/opencpn-plugins-manual/opencpn-plugins-manual/0.1/index.html)

Your work on the OpenCPN manual in the DokuWiki has been converted to asciidoc. Having the manual in your own repo means that any changes will appear in the OpenCPN plugins manual after it has been rebuilt. There is a link between the build process (Antora) and the Github repository.

We are starting to document the tools needed but time is limited.

**Reading the adoc files**

Firefox and Chrome have an extension for reading the format: asciidoc. Called Asciidoctor.js Live Preview:
    https://github.com/asciidoctor/asciidoctor-chrome-extension/

This allows a preview of the page as it would appear in HTML.

**OpenCPN Plugins Manual**

The plugins manual when updated is here:

https://rasbats.github.io/opencpn-plugins-manual/opencpn-plugins-manual/0.1/index.html

**Editing asciidoc**

For minor edits a text editor can be used. Alec uses Vi.
I use VS Code with the asciidoc extension (opensource Win, Lin, Mac).

**Syntax for the markup:**

   [https://docs.asciidoctor.org/asciidoc/latest/syntax-quick-reference/#ex-ul-max](https://docs.asciidoctor.org/asciidoc/latest/syntax-quick-reference/#ex-ul-max)

This is all going to take some time. The idea is that developers will have the individual plugin manuals in their repositories. Initially I am using modules made from the OpenCPN dokuwiki so that developers will not need to repeat their work, only edit as needed.