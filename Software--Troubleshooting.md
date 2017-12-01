# R & RStudio

## Using View() is very slow - RStudio v1.1.336 on Windows 7 in an enterprise environment

In RStudio `View(iris)` is very slow - it locks up RStudio for ~5-10s or more.

Run the following to find out your HOME directory:

`$ echo $HOME` 

This returns `/h/` - your Home drive on the network

If you run:

`$ setx HOME $USERPROFILE` (in bash)

OR

`> setx HOME "%USERPROFILE%"` (in CMD) 

this sets `HOME` to `c:/Users/[username]`, and it appears to fix the problem - `View(iris)` is now fast everywhere!

Caveat: It is likely that currently you have all of your dotfiles (.Rprofile, .Renviron, .gitconfig, .bashrc, etc.) in your `H:/` (home network) drive because that is (has been) the `HOME` directory. If you set `HOME` to `c:/Users/[username]` as above, you will need to move all of your dotfiles there.