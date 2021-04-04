This page shows how to set up the build:

[https://gitlab.com/antora/antora/-/issues/284](https://gitlab.com/antora/antora/-/issues/284)

It involves creating an empty git repository in the folder where you are using playbook.yml.

~~~
git init .
touch .gitignore
git add .gitignore
git commit -m 'initialize repository
~~~


After this you need a structure like the following:

![structure](https://raw.githubusercontent.com/wiki/Rasbats/opencpn-plugins-manual/local.build.structure.png)

The watchdog folder has the same structure and files as the initial one. antora.yml does not need editing.
