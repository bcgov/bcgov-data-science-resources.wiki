## Intro to Git & GitHub for the R User

This is the outline of a tutorial for R users to learn the basics of using Git and GitHub, using a combination of command-line Git and the Git graphical user interface (GUI) in RStudio. Content includes *some Git & GitHub basics for collaborating with yourself*.

## Prerequisites
- R and RStudio installed
- [Git installed](https://git-scm.com/downloads)
    - *Note:* the new git for Windows (v 2.15.1 or higher) has an installation option for what editor you would like to use - select **Nano**. If you have an older version of git I recommend reinstalling git and choosing **Nano** as your git editor instead of **Vim** (the default) - it will save you much pain.
- GitHub account, with [Two-Factor Authentication enabled](https://help.github.com/articles/securing-your-account-with-two-factor-authentication-2fa/) and both personal and work email on account (or just work email)
- Read the B.C. Policy Framework [cheatsheet](https://github.com/bcgov/BC-Policy-Framework-For-GitHub/blob/master/BC-Gov-Org-HowTo/Cheatsheet.md)
- Read [Git and GitHub are not the same thing](https://jahya.net/blog/git-vs-github/)

## Discussion 
- What is Git, and how is it different from GitHub
- BCGov Github Policy Framework ([cheatsheet](https://github.com/bcgov/BC-Policy-Framework-For-GitHub/blob/master/BC-Gov-Org-HowTo/Cheatsheet.md))
  
## Git Tutorial
### Example 1
**Getting started with Git and GitHub**

1. Open a [Command Line Interface (CLI)](https://en.wikipedia.org/wiki/Shell_(computing)) (often called a Shell or Terminal, git for Windows comes with a command line interface called "bash")
2. Local configuration: Set up git globally with our username and email address; these are things that will apply to all repositories we create, and this information will be stored with every commit we make:
    ```
    git config --global user.name 'Firstname Lastname'
    git config --global user.email 'firstname.lastname@gov.bc.ca'
    ```

3. GitHub - create repository in personal account (check initialize with a README.md)
4. Clone the repository we just created (using the command line, then show in RStudio)
    - on the repository page in GitHub, click "clone or download" and copy the url
    - in the command line:
        ```
        git clone [paste the url here]
        ```
        _Note: in the Windows git bash command line interface, paste with Shift+Insert or right-click -> paste_
    - this creates a new directory with the same name as your repository, and pulls down whatever is in the repository on GitHub (this time just the `README.md` file)
5. Create an RStudio project in the new directory
    - This adds a `.Rproj` file, and a `.gitignore` file (explain the `.gitignore` file)
    - Commit these as first commit

6. Create a new R file, and build up a short script with 2-3 commits (simple tidyverse dplyr/ggplot2 stuff) - use the Terminal and RStudio GUI side by side:

    ```r
    library(dplyr)
    library(ggplot2)
    
    data("mtcars")
    
    glimpse(mtcars)
    
    # Commit - 'Load libraries and load data'
    
    mtcars_summary <- mtcars %>%
      group_by(cyl) %>% 
      summarise(mean_displ = mean(disp), 
                mean_hp = mean(hp))
  
    # Commit - 'summarize disp and hp by cyl'
    
    ggplot(mtcars, aes(x = disp, y = hp, colour = cyl)) + 
      geom_point()
    
    # Commit - 'Sometimes a graph is more informative than a table'
    ```

7. Push (and setup authorization to push to GitHub)

    1. Turn on the credential helper to cache your credentials (so you only need to do this once):

        a. Windows ([more detailed instructions here](https://help.github.com/articles/caching-your-github-password-in-git/#platform-windows)):
        ```
        git config --global credential.helper wincred
        ```
       
        b. Mac ([more detailed instructions here](https://help.github.com/articles/caching-your-github-password-in-git/#platform-mac)): 
        ```
        git config --global credential.helper osxkeychain
        ```

    2. [Set up a personal access token](https://help.github.com/articles/creating-an-access-token-for-command-line-use) for accessing GitHub repositories - I recommend giving it `gist`, `repo`, and `user` scope. *Make sure you copy the token now as you won't be able to later*
    3. Add, commit, and push your changes:
        ```
        git push -u origin master
        ```

        At this point you'll be asked for your username and password. Enter your username, then in the password prompt *paste your Personal Access Token you created in step 2*. (_Note: in the Windows git bash shell, paste with Shift+Insert or right-click -> paste_)

    4. Now push AGAIN.
        ```
        git push
        ```
    
        You should NOT be asked for your username and password, instead you should see `Everything up-to-date`.

    5. Look at the page on GitHub and rejoice!

8. Edit the `README.md` file _on GitHub_ to say what your repository is about.

9. Now our local copy of the repository is _behind_ the origin, so we need to update our local clone:
    ```
    git pull
    ```

10. Once more to practice - edit `README.md`, then `add`, `commit`, and `push`

### Example 2: 
**Opening a new repository and populating the folder with the required fiels (e.g. licence, README) using the `bcgovr` R package**

1. In GitHub -> create a new repository called bcgovr_analysis in your personal account. You don't need to initialize a README, a .gitignore file or a licence file&mdash;you are opening an *empty* repository and you will add these files using `bcgovr`

2. Copy the URL of the repository, you'll need it to set up your local repository in the next step.
                                                                    
3. Clone the repository via RStudio GUI. At the end of this step you should have RStudio open with the working directory in the locally cloned&mdash;and empty&mdash;repository you just made. 
                                                                    
4. Install bcgovr: 

    ```
    library(devtools)
    install_github("bcgov/bcgovr")
    ```

    And then load `bcgovr` and run: 

    ```
    library(bcgovr)
    analysis_skeleton()
    ```

5. Switch over to the Terminal tab of RStudio or open a your command line tool (Terminal or bash) and change directories to the analysis directory you are working on. In the terminal type:

     ```
     git status
     ``` 

     This should mimic what's in the Git tab in the Environment pane in your RStudio window.

6. **Stage** all the changes by either 

    ```
    git add -A
    ``` 

    OR 

    Select all the boxes in the Git tab in the Environment pane. Take this moment to highlight being careful with the `git add -A` 
    command; great power great responsibility.

7. **Commit** your files with an informative message like: 

    ```
    git commit -m "First commit of README file"
    ```

8. **Push** your files to github. Go from local to remote repository: 

    ```
    git push origin master
    ```


