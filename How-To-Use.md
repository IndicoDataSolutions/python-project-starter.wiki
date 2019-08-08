1. Clone this repository into a folder with a new project name.
2. Run:
```
./bin/project_initialization.py \
    --author {author} \
    --email {email} \
    --description {description} \
    --package {package_name}
```
3. `git remote remove origin`
4. `git remote origin add <new repo>`
5. `git commit -a --amend -m "Project Init"`
6. `git push -u origin master`

