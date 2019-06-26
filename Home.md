### wiki和文档的区别与作用
 - 文档是用来保存规范化的资料，用于后续的阅读    
 - wiki是在开发阶段着重使用的资料，主要用于开发者之间进行沟通，所用图表，语言不必太严格化（比如需求描述中，最开始的形式可以灵活一点）    
 - 当然wiki和文档在内容上面，会有很多重合。不过有些内容文档化的语言/图表更加易于理解和开发，所以wiki上有些链接上只是一个传送门，比如api管理，UI管理

[Lack List](https://github.com/sysu-change/Dashboard/wiki/Lack-List)

## 项目指导
### 所有人
 - 项目经理在[看板](https://github.com/orgs/sysu-change/projects)发布任务（当然群里面也会通知），主要发布给UI设计师，产品经理，前后端架构师
 - 当完成某些任务或取得进展，可以写在看板上，参考[往届项目看板](https://github.com/orgs/rookies-sysu/projects?query=is%3Aclosed)  
 - 需要在[X4](https://github.com/sysu-change/Dashboard/tree/master/record_documents)中写一点技术报告（自己创建md文件push上去），在[X5](https://github.com/sysu-change/Dashboard/tree/master/record_documents)中写个人的final report，另外还需要在[X3 auditing-records](https://github.com/sysu-change/Dashboard/blob/master/record_documents/auditing_records.md)中写下审计记录（审计其他同学的项目，并在该项目中提交审计的issue，具体见[这里](https://sysu-swsad.github.io/dashboard/x3-auditing)）  
 - 在测试过程中，发现了较大bug的，可以填写在[wiki-bug管理](https://github.com/sysu-change/Dashboard/wiki/bug%E7%AE%A1%E7%90%86)上  
 - 填写文档时有疑惑的地方，可参考[往年优秀项目](https://sysu-swsad.github.io/swad-guide/00-project-intro)以及[项目模板](https://sysu-swsad.github.io/dashboard/)中的要求   

### 后端
 - [后端代码](https://github.com/sysu-change/backend)
 - 后端完成api后，可在[postman](https://www.getpostman.com/)上面进行测试
 - 完成第一次迭代后，需要补充一个部署/运行的指南，使得前端能更容易地运行后端代码

### 前端
 - [前端代码](https://github.com/sysu-change/Frontend)
 - 运行测试前端代码时，先从github上将后端代码pull下来，根据指南运行

### 产品经理   
 - 产品经理根据任务，设计产品，用例，领域，状态，功能模型（辅助工具还在寻找中），发布在[wiki-需求管理](https://github.com/sysu-change/Dashboard/wiki/%E9%9C%80%E6%B1%82%E7%AE%A1%E7%90%86)上
 - 产品经理在完成任务时，还需要将相应的资料，图表填写在需求规格说明书中，具体包括[Usecase Diagram（用例图）](https://github.com/sysu-change/Dashboard/blob/master/Requirement/Usecase_Diagram.md)，[Use Cases（用例+活动图）](https://github.com/sysu-change/Dashboard/blob/master/Requirement/Use_Cases.md)，[Domain Model（状态模型）](https://github.com/sysu-change/Dashboard/blob/master/Requirement/Domain_Model.md)，[State Model（状态模型）](https://github.com/sysu-change/Dashboard/blob/master/Requirement/State_Model.md)，[System Sequence Diagram（功能模型）](https://github.com/sysu-change/Dashboard/blob/master/Requirement/System_Sequence_Diagram.md)，[Supplementary Requirements（补充需求）](https://github.com/sysu-change/Dashboard/blob/master/Requirement/Supplementary_Requirements.md)  
 - 关于整个项目，产品经理还需要填写[Investigation（项目前期调研/竞品分析）](https://github.com/sysu-change/Dashboard/blob/master/project/investigation.md)，[Vision（项目愿景）](https://github.com/sysu-change/Dashboard/blob/master/project/vision.md)，[Product Backlog （产品特性库）](https://github.com/sysu-change/Dashboard/blob/master/project/product_baccklog.md)

### 架构师
 - 架构师拿到任务后，需要细化任务，然后在小组里分配任务（在分配给程序员任务时，也需要写在[看板](https://github.com/orgs/sysu-change/projects)上面），架构师根据产品经理设计的用例，设计出类，api和数据库（辅助工具还在寻找中），api的添加，数据库的修改需要体现在[eolinker](https://www.eolinker.com)上面。设计的架构需要发布在[wiki-架构管理](https://github.com/sysu-change/Dashboard/wiki/%E6%9E%B6%E6%9E%84%E7%AE%A1%E7%90%86)上
 - 架构师在完成任务时，还需要将相应的资料，图表填写在设计说明书等文档中，具体包括[Database design（数据库设计）](https://github.com/sysu-change/Dashboard/blob/master/design/Database.md)，[Interface API design（接口 API 设计）](https://github.com/sysu-change/Dashboard/blob/master/design/API.md)，[Architecture design（架构设计）](https://github.com/sysu-change/Dashboard/blob/master/design/Architecture.md)，[Usecase design（用例设计）](https://github.com/sysu-change/Dashboard/blob/master/design/Usecase.md)，[架构设计、详细设计（BCE方法）到应用程序框架映射指南](https://github.com/sysu-change/Dashboard/blob/master/specification/BCE.md)，[部署说明](https://github.com/sysu-change/Dashboard/blob/master/specification/deploy.md)  
 - 关于整个项目，架构师还需要填写[REST API 设计规范](https://github.com/sysu-change/Dashboard/blob/master/specification/API_specification.md)

### UI
 - 架构师在完成任务时，还需要将相应的资料，图表填写在[UI文档](https://github.com/sysu-change/Dashboard/blob/master/design/UI.md)中
 - 推荐使用[xiaopiu](https://www.xiaopiu.com)辅助UI设计   
 
### 测试
 - 测试人员的测试用例和计划需要发布在[wiki-测试管理](https://github.com/sysu-change/Dashboard/wiki/%E6%B5%8B%E8%AF%95%E7%AE%A1%E7%90%86)（测试的设计模板可以参考[eolinker](https://www.eolinker.com)上的样例）  
 - 测试在完成任务时，还需要将测试方案，测试报告填写在[测试文档](https://github.com/sysu-change/Dashboard/tree/master/test)中（自己创建文件然后push）。可以参考[往届项目的测试](https://baoleme.github.io/Dashboard/)
 - 在测试过程中，发现了较大bug的，可以填写在[wiki-bug管理](https://github.com/sysu-change/Dashboard/wiki/bug%E7%AE%A1%E7%90%86)上  


## 参考
[别人的项目](https://shimo.im/sheets/tDtyTJC1uCM31pyy/MODOC)  
[往年优秀项目](https://sysu-swsad.github.io/swad-guide/00-project-intro#5%E5%BE%80%E5%B1%8A%E4%BC%98%E7%A7%80%E4%BD%9C%E5%93%81)  
[项目模板](https://sysu-swsad.github.io/dashboard/)


## 学习
### git/github
### 项目组织与管理工具与经验
### 原型设计与构建
### 需求分析
~~[案例 2018 需求分析的思路转变](https://blog.csdn.net/qq_34112279/article/details/80954526)~~(作者已删除)  
[备份](https://github.com/sysu-change/Dashboard/blob/master/help/%E9%9C%80%E6%B1%82%E6%80%9D%E8%B7%AF%E7%9A%84%E8%BD%AC%E5%8F%98.md)
### 架构设计与模式
### 表现层设计技术（VUE等 js 技术）
### 服务层设计技术（Web，REST，gRPC 等技术）
### DevOps 技术（CI/CD工具链，docker技术）
### 接口设计
接口测试[postman](https://www.getpostman.com/)  
### 测试
接口测试[postman](https://www.getpostman.com/)  
js单元测试[mocha](https://mochajs.org/)
压力测试[Jemter](http://jmeter.apache.org/)