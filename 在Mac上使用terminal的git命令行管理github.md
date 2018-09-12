1. 一般mac上都是自带git的，但是我们还是先运行一下git命令确保已安装。
```
git
usage: git [--version] [--help] [-C <path>] [-c <name>=<value>]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
……
```
2. 本地的git仓库和github服务器之间是通过ssh加密的。运行ssh命令确保已安装。
```
ssh  
usage: ssh [-46AaCfGgKkMNnqsTtVvXxYy] [-b bind_address] [-c cipher_spec]  
         [-D [bind_address:]port] [-E log_file] [-e escape_char]   
……
```
3. 在~/.ssh目录中创建SSH Key 
```
mkdir ~/.ssh  
cd ~/.ssh  
ssh-keygen -t rsa -C username@example.com(github的登录邮箱)  
```
一路回车，生成id_rsa和id_rsa.pub两个文件。  
4. 登录github，在setting -> SSH Keys -> Add SSH Keys中把id_rsa.pub中的内容添加到key中。title中可以随便填写易于记忆的名称，最好不使用中文。
5. 测试本地是否和github建立了连接  
```
ssh -T git@github.com  
Hi xxx! You've successfully authenticated, but GitHub does not provide shell access.   
```
如果出现上面的结果，就证明连接成功。  
但是我因为在第三步的时候，没有一路回车，使用了自己定义的文件名github_rsa，所以出现了下面的提示   
```
git@github.com: Permission denied (publickey).   
```
这个也没关系，使用下面的命令把文件名添加到ssh中  
```
ssh-add ~/.ssh/github_rsa  
```
好了，再测试连接，成功了。  