## Fork
![image](https://github.com/GuiCalhau/Labo/assets/143067789/fe2e3c70-9d47-4ea0-a104-3697e9420c45)

## Cloner le dépôt
```
git clone https://github.com/GuiCalhau/Labo.git
```

## voir les diffèrents connexion
```
git remote -v
```
``` bash
origin  https://github.com/GuiCalhau/Labo.git (fetch)
origin  https://github.com/GuiCalhau/Labo.git (push)
```
## Ajouter la connexion avec le upstream 
```
git remote add upstream https://github.com/CPNV-ES-MON1/Labo.git
```
```bash
origin  https://github.com/GuiCalhau/Labo.git (fetch)
origin  https://github.com/GuiCalhau/Labo.git (push)
upstream        https://github.com/CPNV-ES-MON1/Labo.git (fetch)
upstream        https://github.com/CPNV-ES-MON1/Labo.git (push)
```

## récupérer les ajout/modification dans le upstream
```
git pull upstream main
```
```bash
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), 1.06 KiB | 90.00 KiB/s, done.
From https://github.com/CPNV-ES-MON1/Labo
 * branch            main       -> FETCH_HEAD
 * [new branch]      main       -> upstream/main
Updating 117f0c1..75d9e99
Fast-forward
 home.html | 12 ++++++++++++
 1 file changed, 12 insertions(+)
 create mode 100644 home.html
```
## Ajouter mes modification/ajout dans mon répertoire 
```
git status
```
```bash
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        help.html

nothing added to commit but untracked files present (use "git add" to track)
```
```
git add .
```
```
git status
```
```bash
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   help.html
```
```
git commit -m “”
```
```bash
[main f0a84e8] add help page
1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 help.html
```
```
git status
```
``` bash
On branch main
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```
```
git push
```
``` bash
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 12 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 318 bytes | 318.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/GuiCalhau/Labo.git
   117f0c1..f0a84e8  main -> main
```