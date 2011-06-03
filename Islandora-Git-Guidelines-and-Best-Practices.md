In general we should follow the [[Git guidelines|https://wiki.duraspace.org/display/FCREPO/Git+Guidelines+and+Best+Practices#GitGuidelinesandBestPractices-CommitMessages]] for the fcrepo project since they are sensible.  They go into a lot of detail about line endings which we don't need to worry about as much at the moment. Specifically we should try and do the following, however:

# Commit Messages

Commit messages should follow the guidelines described in detail at http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html.

In summary:

* First line: JIRA issue ID in all caps (if applicable), followed by a brief description (~ 50 characters)
* Second line: blank
* Following lines: more detailed description, line-wrapped at 72 characters. May contain multiple paragraphs, separated by blank lines. Link to the JIRA issue, if applicable.
Use the present tense when writing messages, i.e. "Fix bug, apply patch", not "Fixed bug, applied patch."

Using the git command line tool you can add multi-line commit messages by typing a \ at the end of a line and continuing to type. E.g.,
```console
$ git commit -m "ISLANDORA-110 Cannot delete content model when there is only one left.\
\
Remove logic that prevents delete widget from being drawn."
$ 
```

# Branches
All JIRA issues should be worked on in separate git branches. The branch name should be the same as the JIRA issue number, including all-caps, so ISLANDORA-153, ISLANDORA-118, etc.

When working on a branch, before committing and merging it's best to pull updates from the master branch into your own branch. This makes for more graceful merge logic and more intuitive-looking github graphs. This is discussed extensively in the [[Development in a local branch|https://wiki.duraspace.org/display/FCREPO/Git+Guidelines+and+Best+Practices#GitGuidelinesandBestPractices-Developmentinalocalbranch]] section of the fcrepo git guidelines.

Before merging changes in a branch into master, which should be done as **agreed upon in the weekly committers call**, the JIRA ticket should be resolved with a status of 'Ready to test'.  After merging with master, the local git and github branches are no longer needed.  To delete the branches run the following commands
```console
pc044:islandora aoneill$ git branch -d ISLANDORA-153
Deleted branch ISLANDORA-153 (was 06fcef3).
pc044:islandora aoneill$ git push islandora-master :ISLANDORA-153
To git@github.com:Islandora/islandora.git
 - [deleted]         ISLANDORA-153
```
Once the merge with master is complete, change the fix status of the JIRA ticket to 'Fixed'.