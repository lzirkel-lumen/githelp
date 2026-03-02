## Git Help


### Useful git config items

The first thing to point out about git configurations is the difference
between the global config and a local config.  The global config can be 
thought of as the default.  It is used when no local config is present for 
the current repository.  The global git config is found in your home 
directory, named `.gitconfig`, while the local config is found in the 
`.git` directory found in the root directory of the local repository under
the name `config`.  These files can be edited by hand or they can be 
manipulated using the `git config` command:

    $ git config --global user.email

This command will display the global user.email config value, while the
following:

    $ git config --local user.email

would display the local equivalent.  In the case where a global value 
exists but a local doesn't, the global value will act as a "default", 
although when issuing the above commands the global "default" would *not* 
be displayed using the local version of the command.

#### Identity

As a contributor to a project it is important that your commits are tied
to an identity.  This is done by using your name and email.  In some 
systems these values are defaulted to whatever the system provides, but it
is often preferable to provide these values at the global level for 
consistencies sake.  I personally find this a good idea as I make 
contributions from multiple systems that use different operating systems
and thus those default values could, and most likely would, differ.
Therefore I find the following commands useful:

    $ git config --global user.name "Louis Zirkel III"
    $ git config --global user.email "louis.zirkel@lumen.com"

The specific values used would obviously change if someone else were to use
these commands, but this effectively sets your identity for commits into
your project repositories.

#### Paging

I find it useful to have some commands run through a pager and others not,
for example when I am inspecting the branches in a repo I don't often find
a pager helpful.  Conversely when I am review the log or viewing a diff, a
pager is a great deal of use.  My personal preference is to disable paging
by default, and then enable it for the commands that it makes the most 
sense for.

    $ git config --global core.pager ""
    $ git config --global pager.diff "less -FX"
    $ git config --global pager.log "less -FX"


