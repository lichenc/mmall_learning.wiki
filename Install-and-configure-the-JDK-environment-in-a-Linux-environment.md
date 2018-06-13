# jdk安装 

## 1、检查jdk是否安装
rpm -qa |grep jdk
## 2、卸载jdk
sudo yum remove XXX
## 3、赋予权限
sudo chmod 777 jdk-7u80-linux-x64.rpm
## 4、安装
sudo rpm -ivh jdk-7u80-linux-x64.rpm
## 5、默认安装路径
/usr/java
## 6、配置环境变量
1）sudo vim /etc/profile

2)export JAVA_HOME=/usr/java/jdk1.7.0_80
  export CLASSPATH=.:$JAVA_HOME/jre/lib/rt.jar:
  JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar

3)export PATH添加$JAVA_HOME/bin

4)保存推出  :wq

5)使配置生效 source /etc/profile