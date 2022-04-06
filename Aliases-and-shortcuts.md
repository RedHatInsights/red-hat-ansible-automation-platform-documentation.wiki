===== `git log` alias

When you are backporting commits or syncing release branches, you will check the `git log` frequently. 

For convenience, create an alias for this command. Add the following line to your `~/.zshrc` (mac) or `~/.bashrc` (Linux) file:

  alias gl='git log --oneline -n $1'

Run `source ~/.zshrc` or source `~/.bashrc` afterwards, to get the alias working.

To use this alias, specify the number of commits you would like to view:

  $ gl <number_of_commits> [<branch-name]

For example:

`$ gl 3` lists the 3 most recent commits in the current branch.            
`$ gl 3 master` lists the 3 most recent commits in your local `master` branch.
`$ gl 3 upstream/2.1` lists the 3 most recent commits in the `2.1` branch of the `upstream` Github repo.
