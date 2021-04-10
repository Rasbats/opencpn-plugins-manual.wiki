A small team is working on updating the OpenCPN manual. I am working on the Plugins manual. 

A link to the demo for what we have so far is here:

[https://rasbats.github.io/opencpn-plugins-manual/opencpn-plugins-manual/0.1/index.html](https://rasbats.github.io/opencpn-plugins-manual/opencpn-plugins-manual/0.1/index.html)

The output seen by the user is still HTML but is produced from asciidoc files. The git for the manual is here:

[https://github.com/Rasbats/opencpn-plugins-manual](https://github.com/Rasbats/opencpn-plugins-manual)

"are there tools that "automagically" converts markdown markup language (eg. the README.md file in the github repo) to asciidocs ?"
Yes I have made an amateur python script for this.

A PR will be made to move this module to a manual folder in your repo (master branch), along with an antora.yml file to allow the collection of the data. When accepted the module in the opencpn plugins manual repo is deleted. Future source for the manual is your repo. The data is collected everytime a build is made or requested after a plugin manual edit.

The asciidoc files are easily edited with a text editor or something like VS Code. When edited they can be viewed with Firefox with the asciidoc extension.

Your work on the OpenCPN manual in the DokuWiki has been converted to asciidoc. Having the manual in your own repo means that any changes will appear in the OpenCPN plugins manual after it has been rebuilt. There is a link between the build process (Antora) and the Github repository.

We hope to move the git under the "github.com/opencpn/"  umbrella. Rasbats is only a temporary test basis.

**Reading the adoc files**

Firefox and Chrome have an extension for reading the asciidoc format. Called Asciidoctor.js Live Preview:

[https://github.com/asciidoctor/asciidoctor-chrome-extension/](https://github.com/asciidoctor/asciidoctor-chrome-extension/)

This allows a preview of the page as it would appear in HTML.

**Editing asciidoc**

For minor edits a text editor can be used. Alec uses Vi.
I use VS Code with the asciidoc extension (opensource Win, Lin, Mac).

**Syntax for the markup:**

[https://docs.asciidoctor.org/asciidoc/latest/syntax-quick-reference/#ex-ul-max](https://docs.asciidoctor.org/asciidoc/latest/syntax-quick-reference/#ex-ul-max)
 