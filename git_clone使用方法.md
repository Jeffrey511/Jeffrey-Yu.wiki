##从git上获取资源，gitclone
一 、设置git
设置git的user name和email：
$ git config --global user.name "xxx"
$ git config --global user.email "xxx@gmail.com"
查看git配置：
$git config --lis
 
二、生成SSH密钥过程
1.查看是否已经有了ssh密钥：C:\Users\admin\.ssh
如果没有密钥则不会有此文件夹，有则备份删除

2.生存密钥
$ ssh-keygen -t rsa -C "gudujianjsk@gmail.com"
按3个回车，密码为空这里一般不使用密钥。
最后得到了两个文件：id_rsa和id_rsa.pub

3. 在github上添加SSH key
在github上点击“setting”，找到添加SSH key的菜单，然后新增SSH key；把文件id_rsa.pub  里面的内容全部复制到 key编辑框中，保存完毕；

三、clone到本地

1. 创建目录： mkdir api_fuzz_test

2. 进入代码目录：cd api_fuzz_test

3. git 初始化： git init

4. 下代码到本地 ： git clone git@xxx:FinTest/api_fuzz_test.git