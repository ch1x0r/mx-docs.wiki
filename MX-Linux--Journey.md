Welcome to the mx-docs wiki!  My  MX  Linux Journey

First, make installation or simple get started.
Then a quick start on using the system. Keep full guide  but make other smaller offerings.

The main purpose of the contribution is to see if we can create an efficient workflow to update docs.

Git is fantastic about the efficiency where versioning and updates take less time because of the focus of only what changed. Like rsync.
So the goal here is to find a simple, effective way to update docs in a timely and as much as possible error free way.

Using an editor like Libre works. 
However, streamlining the workflow, allowing additional contributions using git, markdown or even rst, git sphinx, jekyll, or some generation tool, could be useful in keeping documentation up to date. 
In the case of the user guide, code snippet insertion may not be needed. 
However, when code gets updated, a CI/CD to the repo to update guides based on code changes is necessary.
Reduces error - as long as the orig is fine! :)
See Apache TVM docs and tutorial process.

Insertion of content into a file is as simple as a sed -i

Scripts could be written.
The guide could use pandoc... output to WHATEVER

A script to strip headings into files can be used to create md/xml/and or rst files. 

The challenge here is to offer different non proprietary workflows as Libre uses DLL - at least one file.

Is forking Libre into a non proprietary software an option. Perhaps.
It is not unheard of for a distro to fork projects within.

For example - xmms
Used in different distros with different names. 

LibreOffice code base is sloppy anyway... 