# 合成资料字典

`fixtures/records.json` 是记录数组。`id` 全局唯一，`kind` 是类型，`links` 指向本资料集内的记录。身份按稳定ID判断，不能以名称替代。日期采用ISO 8601；带时区的时间按实际时刻比较。输入可继续新增，样例数量不是产品容量。

## 业务含义

- `contribution`：金额单位为分，null表示缺少险种证据，不等于缴费零。receipt相同才是同一笔事实修订。
- `employment`：日期区间左闭右开，按缴费所覆盖的实际工作日期核实归属。
- `eligibility`：graduate_2026、graduate_unemployed_2y、unemployed_6m、poverty_prevention为可申请类别。
- `month`：不重复占用月数；政策生效与劳动关系满足当月所覆盖缴费的日期才计入。

## 记录与字段

- `person`：示例ID为 `person-a`；业务字段 `name`。
- `employer`：示例ID为 `employer-a`；业务字段 `industry`, `size`。
- `eligibility`：示例ID为 `status-a`；业务字段 `category`, `startsAt`, `until`。
- `employment`：示例ID为 `job-a`；业务字段 `startsAt`, `until`。
- `policy`：示例ID为 `policy`；业务字段 `applyBy`, `payBy`, `maxMonths`, `ratio`。
- `contribution`：示例ID为 `fee-1`；业务字段 `month`, `pensionMinor`, `medicalMinor`, `unemploymentMinor`, `receipt`, `revision`。
- `incoming-contribution-correction`：示例ID为 `correction-8`；业务字段 `receipt`, `revision`, `pensionMinor`, `medicalMinor`, `unemploymentMinor`。

`incoming-`类型及申请、提议记录只是可提交的输入事实，不表示已受理、已签认或已执行。对事实的审核、权限控制和业务后果没有在联调程序里实现。

政策用于合成流程验证；补贴月按本人申请的缴费月份核定，category所列条件由有权来源确认，不从姓名推断。

`fixtures/actors.json` 的token只供本地演练。应用应从已验证身份取得权限，不能信任请求自行声明的角色。

申请可在截止前登记拟领取的连续月份，未来月份仍要等待当月实际缴费后才可核定；提前申报不等于提前取得补贴。application-a覆盖的月份用于核对跨年及十二月上限。

身份中的 subjectId 表示该账号代表的业务主体：个人角色代表本人，企业或机构角色代表相应机构；志愿者及行李操作员代表其获授权站点。organisation 是所属机构，不代替个人、学校、采购组或站点的访问范围。账号的实际动作权限仍按其角色及业务关系判断。所有身份均为本地合成账号。

status-a 的有效期是本地演练资格来源给出的区间，覆盖十四个申请月份；资格来源事实不代表所有月份已经取得补贴权益。
