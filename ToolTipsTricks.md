The tools we use in alphabetic order. 

## Drawing tools
* [Draw IO](https://www.draw.io/) - this will make Dia obsolete!

## Eclipse
 * In `Project Explorer`, there's a button with two arrows, its tooltip says `Link with Editor`. When enabled, the file in your editor is then marked in the `Project Explorer`.
 * Check out http://www.eclipseonetips.com/tips-archive/

## floating point conversion
 * See [this link](http://www.h-schmidt.net/FloatConverter/IEEE754.html) for binary representations of IEEE 754 floating point (which is used in Cortex M4 FPU)

## git

We use `git`. Look [here](https://www.atlassian.com/git/tutorials) for a good tutorial.
*  `git update-index --chmod=-x FILENAME` remove executable permissions (they show up in cygwin).

### git workflow
* The FCB team uses different approaches:
 * There is also `git` integration available for Eclipse
 * `git` may be used from the command line in `cygwin`
 * There are also tools like [GitHub for Windows](https://desktop.github.com/) and [SourceTree](https://www.atlassian.com/software/sourcetree/overview)
* `git config user.email "someone@somewhere.com"` set email address BEFORE committing
* Clone repo: `git clone https://github.com/afconsult-south/dragonfly-fcb.git your-repo-name`
* Development:
 * `git checkout -b issueNNN_this_issue_is_about remotes/origin/any_remote_branch_name` create a new branch to track a remote branch. `any_remote_branch_name` should be `master` if you are starting FCB development.
 * commit changes to this branch. 
 * Periodically rebase or merge from master branch to pull in the latest `master` changes.
 * When done: make sure local branch is up to date with remote `master` then push this branch to remote `master` branch. 
 * Alternatively, push the local branch to a remote similarly named `issueNN_this_issue_is_about` to collaborate with other team members or to back up changes.


## GNU Tools ARM Embedded
This is our toolchain for compiling FCB, currently we use version `4.9 2015q1`
* _Troubleshooting_ When we use `sprintf` functions we get errors with `sbrk` not being defined when linking the code. Remedy: add `-specs=nosys.specs` in `Project->properties->C/C++ Build->Settings->Tool settings->Cross ARM C++ Linker->Other target flags`

## IDE
Eclipse is being phased in, see [[Getting started]].

## Python
* We use Python 2 due to it having more libraries than Python 3.
* Installation on Win7 PC:
 * Create a folder named `C:\Programs` on your workstation. Having an installation folder without blank spaces always helps with CLI usage.
 * Download appropriate Python 2.7.10 version from: https://www.python.org/downloads/windows/
 * Install IDE: google Python IDLE & install unless included with above install.
* It is possible to use Eclipse as a python IDE with for instance the `PyDev`plugin. 
 * How to install & configure PyDev: https://www.youtube.com/watch?v=fAa80SpQJHo
 * See further suggestions: http://pythoncentral.io/the-best-python-ides-you-can-use-for-development


## SciLab
SciLab is free mathematics software, its syntax is not compatible with MatLab although there is a MatLab-to-SciLab script conversion tool
* Introduction (PDF): http://www.scilab.org/content/download/247/1702/file/introscilab.pdf
* There is a debugger named [SciPad](http://wiki.scilab.org/Scipad%20debugger%20inner%20beauties#The_Scipad_debugger_-_Some_sort_of_a_white_paper) - not yet evaluated.

## Termite
This is a terminal emulator used to view printouts via a USB cable to a Windows PC.

![](https://github.com/afconsult-south/dragonfly-fcb/blob/master/Tools/Termite/termite_settings_dragonfly-fcb.png)

## Wiki
* Show Link to image in repository: `![](https://github.com/afconsult-south/dragonfly-fcb/blob/master/doc-latex/images/AF_Logotype20141_Black.png)`. The link can be obtained by right-clicking the image in the repository browswer and select `Copy location` in Windows or similar.
 * The result will be this: ![](https://github.com/afconsult-south/dragonfly-fcb/blob/master/doc-latex/images/AF_Logotype20141_Black.png)
* We use Markdown syntax ([see this link](http://daringfireball.net/projects/markdown/syntax))
* To introduce a search field for the repository's Github wiki, install the following browser plugin: https://github.com/linyows/github-wiki-search
 * Firefox installation is a bit broken. First [install GreaseMonkey](https://addons.mozilla.org/ja/firefox/addon/greasemonkey/)
 * Then click the `github-wiki-search.user.js` in the linyows repository. Then click `Raw` Firefox should now display a dialog box to install.

## Workstation
FCB software is developed on a Windows PC running MS Windows 7.