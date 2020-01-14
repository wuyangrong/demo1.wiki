## 提纲

#### 工作回顾

1. ##### pdd订购记录、登录日志、PV/UV对接大后台

2. ##### pdd批量编辑

3. ##### pdd促销水印-活动任务优化

4. ##### 其他

#### 规范

1. ##### 前端规范

2. ##### 后端规范

#### 最佳实践

1. ts
2. less

#### 程序员修炼之道读后感



## 正文

#### 工作回顾

1. ##### [pdd订购记录、登录日志、PV/UV对接大后台](https://git.darcytech.com/repos/jiaoyi/ares-pdd/issues/18#note_612638)

   刚入职，在林奕彰同学的帮助下，搭建了开发环境、大致熟悉了整个项目的结构和开发流程， 然后开始做一些issue进行实践，第一个比较完整的issue是订购记录、登录日志、PV/UV对接大后台。

   - 通过查看大后台的接口文档以及和大后台同学的对接，确定了需要使用哪些接口
   - 通过查看pdd接口文档，确定了需要使用的pdd接口
   - 熟悉当前pdd的系统任务代码，增加登录日志上传、订购记录同步、订购记录上传任务
   - code review，由于之前写代码都比较随意，review提出了很多问题，进行大量的修改之后才让代码好看了点。通过review提的建议，也让我代码水平有了一定的提升。

2. ##### [pdd批量编辑](https://git.darcytech.com/repos/jiaoyi/ares-pdd/issues/29)

   这个issue，我主要的任务是和杨赛同学一起完成后端任务的开发（参考淘宝赤兔商品的批量修改）。

   由于参考的代码中任务执行方法中有较多入参复杂的方法且参数传递过多，代码比较冗余。所以我们提取各种类型任务共同逻辑，抽象父类，让子类只用实现各自任务的特殊逻辑，使用多例bean，在创建bean的时候初始化好属于当前任务的信息。让代码变得整洁了些，逻辑也更加清晰了。

   这个任务是组内同学一起帮忙讨论方案，推出修改点，然后一起评审代码，让我感觉非常有团队感。

3. ##### [pdd促销水印-活动任务优化](https://git.darcytech.com/repos/jiaoyi/ares-pdd/issues/53)

   任务点主要有，支持活动水印的多位置投放，支持对活动中的单个商品进行操作。这是一个前后端都有的任务，由于之前前端接触较少，所以开发的比较困难，最后通过学习和请教同学完成了，也是感觉很有成就感。

   整个issue，有前后端、数据库字段改动、索引增删、历史数据处理脚本，是入职以来整个开发流程最完整的一次实践。

   这是一个前后端都有的任务，由于之前前端接触较少，所以开发的比较困难，最后通过学习和请教同学完成了，也是感觉很有成就感。

4. ##### 其他

   issue：[pdd QQ群点击支持自动打开群聊天](https://git.darcytech.com/repos/jiaoyi/ares-pdd/issues/19)、[pdd价格水印支持用户设置](https://git.darcytech.com/repos/jiaoyi/ares-pdd/issues/67)、[淘宝价格水印支持用户设置](https://git.darcytech.com/repos/ares/issues/1432)、[pdd小兔服务工具](https://git.darcytech.com/repos/jiaoyi/ares-pdd/issues/65)、[pdd上传水印后，页面不会自动刷新](https://git.darcytech.com/repos/jiaoyi/ares-pdd/issues/88)

   bug：[pdd专题推广分享时未复制链接](https://git.darcytech.com/repos/jiaoyi/ares-pdd/issues/77)、[淘宝水印编辑页编辑区底图问题](https://git.darcytech.com/repos/ares/issues/1446)

#### 规范

1. ##### 前端规范

   - 使用ts，规范入参、出参
   - ui统一使用antd，规范整体样式
   - 使用lodash，让代码更加整洁

2. ##### 后端规范

   - Java使用公司规范的类库，多用stream，使代码更加整洁
   - mysql规范字段、索引的创建

#### 最佳实践

1. ts

   接口返回的参数在对应的ts文件里面定义好interface，写组件的时候在最上方定义好需要使用的interface。

2. less

   颜色大小等样式尽量使用default.less里面定义好的参数

#### 程序员修炼之道读后感

负责，对自己的代码负责，出现问题时，不是找借口，而是承担起来，给出解决方案。有错就改，看到有问题的代码及时修改，早重构、多重构，避免重复代码。注重团队合作，多交流，不要一个人闷头开发。

