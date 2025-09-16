# Linux Cheat Sheet

A concise, example-first reference. Tested on macOS (zsh) and Linux shells.

---

## Linux Command

1. **pwd** – print working directory
   ```bash
   pwd
2.ls -alh

3.cd -

4.mkdir -p mydir/subdir
rmdir emptydir

5.touch notes.txt

6.cp -ri src/ dst/

7.mv oldname.txt newname.txt

8.rm -i file.txt
rm -r dir_to_delete

9.cat file.txt
less long.txt

10.head -n 20 file.txt
tail -f app.log

11.grep -ri "pattern" .

12.find . -type f -name "*.md"

13.chmod +x script.sh
sudo chown user:group file.txt

14.df -h
du -sh *

15.ps aux
top

16.kill 1234

17.curl -I https://example.com

18.tar -czf archive.tgz folder/
zip -r archive.zip folder/

# Git Cheat Sheet

1. git init
git clone git@github.com:USER/REPO.git

2.git status

3.git add readme.md
git add -A

4.git commit -m "feat: add linux pwd section"

5.git log --oneline --graph --decorate --all

6.git diff
git diff --staged

7.git branch
git branch -d feature-branch

8.git checkout -b linux-pwd
git switch -c linux-pwd

9.git checkout main
git merge --no-ff linux-pwd -m "merge linux-pwd"

10.git remote -v
git remote add origin git@github.com:USER/REPO.git

11.git push -u origin main
git pull

12.git restore readme.md
git checkout -- readme.md

13.echo ".DS_Store" >> .gitignore

14.git stash
git stash pop

15.git tag v1.0.0
git push origin v1.0.0
## Example for pwd
## Example for ls
## Example for cd
## Example for mkdir
## Example for touch
## Example for cp
## Example for mv
## Example for rm
## Example for cat
## Example for head_tail
## Example for grep
## Example for find
## Example for chmod
## Example for df
## Example for ps
## Example for kill
## Example for curl
## Example for tar


### Example for pwd



### Example for ls



### Example for cd



### Example for mkdir



### Example for touch



### Example for cp



### Example for mv



### Example for rm



### Example for cat



### Example for head_tail



### Example for grep



### Example for find



### Example for chmod



### Example for df



### Example for ps



### Example for kill



### Example for curl



### Example for tar

