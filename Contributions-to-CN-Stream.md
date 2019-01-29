For developers/contributors to the CN-Stream project, a GIT repository has been set-up.

## GIT contributions

The GitHub repository is used in other projects in LHEEA using Gerrit Code Review. As a consequence, **each commit message** must include
* Change-Id line
* Signed-off-by line

### Change-Id line

Change-Ids are created at commit time on the client side. A standard *commit-msg* hook is provided by Gerrit, and can be installed in the local Git repository to automatically generate and insert a Change-Id line during `git commit`, when none is defined yet.

To install the hook, you can download it from [gerrit review](https://gerrit-review.googlesource.com/tools/hooks/commit-msg) and copy the corresponding file to `.git/hooks/`

Then ensure that the execute bit is set on the hook script:

> chmod u+x .git/hooks/commit-msg

### Signed-off-by line

The sign-off is a simple line at the end of the explanation of the commit of the form

> Signed-off-by: Random J Developer <random@developer.example.org> 
