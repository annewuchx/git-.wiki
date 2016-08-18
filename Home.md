Welcome to the git- wiki!
git版本回退
git log 查看历史记录
git log  --pretty=oneline    查看历史记录 精简内容
------------------------------------------------------
$ git log --pretty=oneline      前面一连串数字与字母的组合是commit的id
### 3628164fb26d48395383f8f31179f24e0882e1e0 append GPL
### ea34578d5496d7dd233c827ed32a8cd576c5ee85 add distributed
### cb926e7ea50ad11b8f9e909c05226233bf755030 wrote a readme file

------------------------------------------------------
在git中，HEAD表示当前版本，也就是36281.。。。 上一个版本是HEAD^,再上一个版本是HEAD^^。如果回退到上一个版本就是 git reset --hard HEAD^ 此时 git log你就会发现,append GPL找不到了。

### ea34578d5496d7dd233c827ed32a8cd576c5ee85 add distributed
### cb926e7ea50ad11b8f9e909c05226233bf755030 wrote a readme file
如果要再次回到append GPL，怎么办呢？只要窗口没有关闭，就有办法：
git reset --hard 36281  (append GPL前几位id)
但是如果窗口关闭了怎么办呢？使用 git reflog就可以啦。
用git reflog查看命令历史，以便确定要回到未来的哪个版本。

git回退的速度很快，只是将HEAD指针从当前版本移到指定的版本。

