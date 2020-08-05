# How to create add local project to remote repository on GitHub

1. in project folder, create a .gitignore text file for ex. visual studio
2. open Git and type; git init
3. check that .gitignore file is correctly named (without .txt)
  3.1. if it is not. type: git mv <name of file to be changed> <.gitignore> (the new name of that file)
4. to add any file to .gitignore-file and thus remove file from being tracked, type: echo <file name> >> .gitignore
5. type: git status to see that this file has been excluded from being tracked
6. when only the files you want to be tracked is tracked add all files for the commit by typing: git add . 
7. git commit -m "commit message"
8. go to GitHub and create a new repository. important, do not create any README-file!
9. following command will be displayed in the repository:
  9.1. git remote add origin <http-link to the GitHub repository>
  9.2. git remote -v (to check that connection has been established)
  9.3. git push -u origin master
10. DONE

Links:
https://gist.github.com/blackfalcon/8428401 - explains the pull request