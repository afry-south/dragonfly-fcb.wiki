The tools we use in alphabetic order. 

## git

We use `git`. Look [here](https://www.atlassian.com/git/tutorials) for a good tutorial.
*  `git update-index --chmod=-x FILENAME` remove executable permissions (they show up in cygwin).

### git workflow
* `git config user.email "someone@somewhere.com"` set email address BEFORE committing
* Clone repo: `git clone https://github.com/afconsult-south/dragonfly-fcb.git your-repo-name`
* `git checkout -b new_local_branch_name remotes/origin/anyremote_branch_name` create a new branch to track a remote branch. 
 * `remote_branch_name` should be `master` if you are starting FCB development.

## CoIDE
### Installing CoIDE
See the README.md file at the top of the git repo for installation and configuring the toolchain.

### Using CoIDE

#### Usage nuisances of CoIDE
* It has the annyoing habit of re-ordering the `.coproj` files which creates unneccessary `git diff` issues when merging.

## Eclipse
 * In `Project Explorer`, there's a button with two arrows, its tooltip says `Link with Editor`. When enabled, the file in your editor is then marked in the `Project Explorer`.
 * Check out http://www.eclipseonetips.com/tips-archive/

## GNU Tools ARM Embedded
This is our toolchain for compiling FCB, currently we use version `4.9 2015q1`
* _Troubleshooting_ When we use `sprintf` functions we get errors with `sbrk` not being defined when linking the code. Remedy: add `-specs=nosys.specs` in `Project->properties->C/C++ Build->Settings->Tool settings->Cross ARM C++ Linker->Other target flags`

## IDE
Eclipse is being phased in, see [[Getting started]]. CooCox CoIDE is being phased out. See [COIDE](#coide).

## Termite
This is a terminal emulator used to view printouts via a USB cable to a Windows PC.

![](https://github.com/afconsult-south/dragonfly-fcb/blob/master/Tools/Termite/termite_settings_dragonfly-fcb.png)

## Wiki
* Show Link to image in repository: `![](https://github.com/afconsult-south/dragonfly-fcb/blob/master/doc_latex/images/AF_Logotype20141_Black.png)`
 * The result will be this: ![](https://github.com/afconsult-south/dragonfly-fcb/blob/master/doc_latex/images/AF_Logotype20141_Black.png)
* We use Markdown syntax ([see this link](http://daringfireball.net/projects/markdown/syntax))

## Workstation
FCB software is developed on a Windows PC running MS Windows 7.