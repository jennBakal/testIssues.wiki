HERMES Source Code Repositories
===============================

Revisions of the hermes source code were originally tracked solely in a
subversion repository (`vmirep_on_hemes`). The project began the
transition to git on 10/19/2015.

The old subversion repository is still available and may be accessed
with:

    svn co --username=$USERNAME https://redmine.hindsight.psc.edu/svn/hermes/trunk

The primary source code repository may now be cloned with:

    git clone git@hindsight.psc.edu:hermes

`svn` to `git` migration:
-------------------------

`git-svn` was used to export vmirep\_on\_hermes|r2333 of the subversion
repo. The command used to clone was:

    git svn clone https://redmine.hindsight.psc.edu/svn/hermes/trunk hermes.git

This is the last commit made before cloning into git:

    commit 7786aadd48351c2de3660b0c1626639d23f3bd64
    Author: welling 
    Date:   Mon Oct 19 03:09:22 2015 +0000

        Added display of 'empty' fraction in pie plots.

        git-svn-id: https://redmine.hindsight.psc.edu/svn/hermes/trunk@2333 c0c85e88-7b48-49d6-ad45-a8906df79eec

The cloned repository includes an `svn-remote` which may be used to
`git dcommit` changes back to the svn repository:

    [core]
        repositoryformatversion = 0
        filemode = true
        bare = false
        logallrefupdates = true
        ignorecase = true
        precomposeunicode = true
    [svn-remote "svn"]
        url = https://redmine.hindsight.psc.edu/svn/hermes/trunk
        fetch = :refs/remotes/git-svn

### Commits to `vmirep_on_hermes`

If the above `svn-remote` is defined in the `.git/config`, then it is
possible to push commits to the svn server using `git dcommit`

See
[here](https://git-scm.com/book/en/v1/Git-and-Other-Systems-Git-and-Subversion)
for more information
