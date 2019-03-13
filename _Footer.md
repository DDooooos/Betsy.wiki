# 搭建Telegram代理方法


## 首先搭建好VM进入配置界面，然后进行以下操作

## 1： _apt install curl _  

## 2：_head -c 16 /dev/urandom | xxd -ps_    

### 然后，进入Telegram 搜索 _MTProxy Admin Bot_   输入 _  /newproxy_

### 接着输入IP:port（port自己任意设置），例如： 35.183.16.142:33222

### 然后回到VM配置页面选中secret码输入。

### secret码形如：**99f7981a85a9db0d20991f7d4a8e2849**

### 之后Bot输出如下内容：
Success!
Your proxy has been successfully registered. You can now pass this proxy tag to the software you are using: **8fc0902cca330be06e239f2ca6671523**.
Here is a link to your proxy server: https://t.me/proxy?server=35.184.16.142&port=33245&secret=99f7981a85a9db0d20991f7d4a8e2849
And here is a direct link for those who have the Telegram app installed: tg://proxy?server=35.184.16.142&port=33245&secret=99f7981a85a9db0d20991f7d4a8e2849

### 继续往下 

### 如果不需要tag(不需要推广TG频道）那step 1 这一步完后，跑3-5就可以

## 3：_curl -fsSL get.docker.com -o get-docker.sh_  

## 4：_sh get-docker.sh_  

## 5：_docker run -d -p **_993**_:443 -v proxy-config:/data -e SECRET=**_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx_** -e TAG=_**yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy**_ telegrammessenger/proxy:latest_
### 将加粗内容改为自己的数据，P为之前设置的端口


### 最后，点击之前TG发来信息中的第二条链接，选择链接代理，Success！！

# 另：
## 搭建好TG代理之后，如要重新搭建新的代理，只需重复步骤3——5，
## secret与tag码仍用第一次的