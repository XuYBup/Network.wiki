###  背景
- CSW上联AR扩容,现有架构口子型上联，静态路由对接，因业务流量增长，需进行上联扩容
- 计划扩容80G--> 160G，交叉上联

###  网络拓扑
![image](https://github.com/XuYBup/Network/assets/111575435/b32ccf57-c67e-45b2-8bcb-316d59034d7c)


###  路由介绍
- ASW--CSW通过EBGP三层对接，CSW学到到的BGP路由做PBR/路由策略重定向下一跳到AR
- CSW--AR静态路由三层对接

###  问题
- PBR/路由策略不能直接定向两个下一跳地址，扩容后路由不会ECMP，只跑原有线路

###  解决
- 可通过配置静态路由联动bfd echo解决

###  具体实施
- 需新增一个重定向下一跳IP地址，通过静态路由+ bfd 指向AR
```
bfd number bind peer-ip peer-ip interface interface source-ip source-ip one-arm-echo
 discriminator local 标志
```