###  背景
- CSW上联AR扩容,现有架构口子型上联，静态路由对接，因业务流量增长，需进行上联扩容
- 计划扩容80G--> 160G，交叉上联
- 原有从其他AS通过EBGP学习的部分路由，配置PBR/路由策略重定向下一跳到AR

###  网络拓扑
![image](https://github.com/XuYBup/Network/assets/111575435/b32ccf57-c67e-45b2-8bcb-316d59034d7c)


