# 基于SpringBoot+Vue的社区家庭医生签约与随访管理系统

**项目编号** `NEW-002`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-002，基于SpringBoot+Vue的社区家庭医生签约与随访管理系统」。具体材料以回复为准。

## 项目简介

把签约、服务包、随访、转诊、考核串成一条线：居民在线签约并选择服务包，医生按计划随访并留痕，异常指标自动预警，管理端可按团队统计签约率与服务完成率。

家庭医生签约多为纸质台账，谁签了、服务包是什么、一年随访几次全靠翻本子。居民不知道自己签了哪个团队，医生换了辖区就断档，考核时数据凑不齐。

#### 适用角色

- **居民**　在线签约、查看服务包、预约随访、查看健康档案。
- **家庭医生**　管理签约居民、执行随访、开转诊单、维护健康档案。
- **团队长**　分配居民、审核随访记录、统计团队绩效。
- **社区管理员**　维护服务包、审核签约、导出考核报表。

#### 核心功能

**居民签约**

- 从选团队到签约生效的全过程。
- **团队查询**　按社区展示团队、医生、剩余签约名额与服务包。
- **在线签约**　填写信息、人脸核身、电子签名，提交后进入审核。
- **服务包选择**　按人群推荐服务包（老年人、高血压、孕产妇等）。
- **签约查询**　查看签约状态、服务包内容、到期时间、责任医生。
- **解约与续约**　到期前 30 天推送续约，解约需填写原因。

**随访执行**

- 医生的日常工作台，重点是到期提醒与快速录入。
- **随访录入**　录入血压、血糖、用药依从性、生活方式，支持语音转文字。
- **异常预警**　血压 ≥ 140/90 或血糖超阈值自动标记异常并提示转诊。
- **随访模板**　按病种预置录入模板，减少重复输入。
- **批量随访**　对同社区同类人群批量生成电话随访任务。

**转诊闭环**

- 上下联动，避免转出去就没了下文。
- **开具转诊**　选择医院科室、填写原因，生成转诊单并可打印。
- **接收登记**　上级医院登记接收，状态回传社区。
- **结果回传**　填写诊断与治疗意见，社区医生可见并纳入档案。
- **超时提醒**　转诊 7 天未回传自动提醒双方。

**考核统计**

- 按团队、按医生出签约与服务数据。
- **签约率**　辖区人口数 vs 签约数，按社区排名。
- **随访完成率**　计划任务数 vs 按时完成数。
- **报表导出**　按季度导出 Excel，供上级考核。

#### 业务流程与规则

**核心业务流程**

居民选择社区与家庭医生团队，提交签约申请并选择服务包。团队长审核通过，生成签约关系与服务计划。系统按服务包生成随访任务（高血压每月、糖尿病每两月等）。医生到期执行随访，录入血压、血糖、用药与生活方式。指标异常触发预警，医生可开具转诊单转至上级医院。年度考核按签约数、随访完成率、转诊闭环率出报表。

**关键业务规则**

同一居民同一时间只能有一个生效签约，重复签约需先解约。团队签约人数达到 capacity 后不再接受新签约，需团队长扩容。随访任务逾期 7 天未完成，自动升级提醒团队长。转诊单开出后 7 天未回传，双方均收到提醒。健康指标异常（血压/血糖超阈值）必须填写处理意见才能提交随访。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-002/10.jpg)

### 功能要点

- 居民签约

- 随访执行

- 转诊闭环

- 考核统计

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-002」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
