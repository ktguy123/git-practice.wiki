Welcome to the git-practice wiki!

# git command
## git clone
`git clone [url]`  
`git clone -b ブランチ名 https://リポジトリのアドレス`  

## git branch
`git branch [branch_name]`  
`git checkout [branch_name]`  

## git status
`git branch`  
`git branch -a`  
`git fetch`  
`git status`  

## stage, commit, push
`git add .`  
`git commit -m [comment]`  
`git push origin [branch_name]`  

## git delete branch (rocal)
`git branch -d [branch_name]`  

## git delete branch (remote)
`git push --delete origin [branch_name]`   

## git rename remote url
`git remote set-url origin https://github.com/suntorybikkle/otter.git`  

## file rename
`git mv Filename NewFilename`