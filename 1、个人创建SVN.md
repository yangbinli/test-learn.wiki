## 这是本人亲测的SVN搭建过程
运行环境Centos 7.0

1、检查是否安装了低版本的SVN
rpm -qa | grep subversion
如果已经安装SVN，则会返回信息：如subversion-1.6.11-9.el6_4.i686
卸载旧版本SVN
yum remove subversion
2、安装SVN
yum remove subversion