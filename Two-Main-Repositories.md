## Rationale

PUMI is currently subdivided into two repositories,
[core][0] and [core-sim][1].

The reason for this is that [Simmetrix, Inc.][2]
considers their C++ API a trade secret, which means
that publishing code that even *calls* their API
would be a violation of their license agreement.

Therefore, [core-sim][1] contains all of
[core][0] plus all source code which directly
calls [Simmetrix][2] APIs.

Conversely, all the code in [core][0] is
open-source software released under the terms
of the [BSD 3-clause license][3]
(with the notable exception of MeshAdapt,
which retains [SCOREC's non-commercial license][4]...).

The result of having two repositories
is that certain operations get quite
complex, as you will see below.
Unless you are a Git expert, please review
our [Git Theory][10] page before reading
the following.

## <a name="remotes"></a> Setting up Git Remotes

The easiest way to coordinate with both repositories
is to set up
[Git remotes][5] to both repositories from
your local copy; this will make your work easier.
One way to set this up is as follows:

```shell
git clone git@github.com:SCOREC/core-sim.git
cd core-sim
git remote add core git@github.com/SCOREC/core.git
git branch --track core-master core/master
```

This leaves you with two local branches:
`master` which tracks [core-sim][1]
and `core-master` which tracks [core][0].
The easiest way to do your work is to
alternate between doing open-source and
Simmetrix-calling work.

## <a name="sync"></a> Maintainers

Most of our changes happen in the [core][0] repository,
and it is one of the responsibilities of a maintainer
to periodically bring changes from [core][0] into [core-sim][1].

Assuming you are using the setup described [above](#remotes),
then you would synchronize the two like this:

```shell
git checkout core-master
git pull
git checkout master
git merge --no-ff core-master
# this merge may produce conflicts, repair these first
# then compile and test the local version of the code
# if the compile and test goes okay, continue:
git push
```

## SCOREC Developers

If your edits to PUMI do not make use of Simmetrix
libraries, please ignore the two repositories
and focus on getting your changes into the [core][0]
repository.

If your work does require Simmetrix libraries, you
will need to be careful to separate out the
source code that calls Simmetrix APIs.
We recommend isolating such code in its own
source file(s).
We also strongly recommend that you separate
this code among commits, so you have some commits
which are only adding/editing Simmetrix-calling
code and the rest of your commits are only
adding/editing open-source code.

Simmetrix-calling work is done like any
normal Git work:

```shell
# make changes
git commit -a
git pull
git push
```

Chances are your open-source changes
will need to be tested using a Simmetrix-capable
local repository (i.e. one that tracks [core-sim][1]),
which is why the example above gives you this by default.
To make them available in [core][0], however,
you will have to [rebase][6] them:

```shell
#this makes a branch to contain you open-source work:
git checkout -b open-branch
# make your open-source changes now
# test them, using Simmetrix functionality as needed
git commit -a
# now go to core master:
git checkout core-master
# make sure your copy of core-master is up to date:
git pull
# rebase your open-source work onto core master:
git rebase --onto core-master master open-branch
# bring the rebased work into core master:
git checkout core-master
git merge --no-ff open-branch
git push
```

This puts your changes in [core][0].
to get them from [core][0] to [core-sim][1],
carry out the maintainer merge process described [above](#sync).
You should now be back on your `master`
branch which tracks [core-sim][1], and your open-source
changes are in both repositories.

## Cherry-picking

The above procedures are error-prone and easy to forget,
so inevitably someone will occasionally make a mistake.
If you have pushed a commit to [core-sim][1] which involves
only open-source code and should be in [core][0] as well,
you can simply [cherry-pick][7] it into [core][0],
which makes a duplicate of it but is not so bad.
First use `git log` to identify the [short SHA-1][8]
(first 7 chars of the hash) of your commit.
We will assume that you have the setup described [above](#remotes),
and that your short SHA-1 is `abcd123`:

```shell
git checkout core-master
git pull
git cherry-pick abcd123
git push
git checkout master
```

[0]: https://github.com/SCOREC/core
[1]: https://github.com/SCOREC/core-sim
[2]: http://www.simmetrix.com/
[3]: https://opensource.org/licenses/BSD-3-Clause
[4]: https://github.com/SCOREC/core/blob/master/ma/LICENSE
[5]: https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes
[6]: https://git-scm.com/docs/git-rebase
[7]: https://git-scm.com/docs/git-cherry-pick
[8]: https://git-scm.com/book/en/v2/Git-Tools-Revision-Selection#Short-SHA-1
[10]: https://github.com/SCOREC/core/wiki/Git-Theory
