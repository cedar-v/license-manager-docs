# 浮动授权 · AI 快速接入

适合多人轮流使用、多台电脑共享并发席位的软件。例如配置 3 席时，可以在 10 台电脑安装软件，最多同时运行 3 个会话。申请和续租需要连接雪松授权云。已占席的会话中途断网，可以继续用到当前租约到期。软件重启后要重新联网申请。

固定设备使用或部署环境长期离线的项目，请看[设备绑定 · AI 快速接入](./ai-quickstart.md)。

## 对接前准备

1. 在雪松授权云中创建或选择产品，记下产品编码。
2. 创建浮动授权，选择该产品，配置并发席位数、续租间隔和离线可用时长。准备一份测试授权码，运行软件时再输入。
3. 用 AI 编程工具打开需要接入授权的**软件项目**，将项目根目录设为工作目录。复制下面的**协议提示词和模板 A**，填入产品编码与授权保护范围。需要席位面板时，再追加模板 B。

客户端直接调用 HTTPS API。请在测试环境或使用专用测试授权码验证。真实授权码和租约凭证请留在运行环境中。

## 第一段 · 协议提示词

```text
<floating_license_protocol>
接口地址：HTTPS + JSON，默认 API_BASE=https://lic.cedar-v.com
PRODUCT_CODE=<雪松授权云中的产品编码，由软件配置提供>

通用约定
- 请求设置 Content-Type: application/json。设置请求超时，避免阻塞界面。
- 响应示例：{"code":"000000","message":"成功","data":{"status":"VALID"}}
- 依次检查 HTTP 状态、code 和 data.status。HTTP 200、code="000000" 表示已处理；只有申请或续租返回 VALID 且租约字段有效，才允许使用授权功能。
- 网络错误、HTTP 429 和 5xx 属于临时失败，429 可遵循 Retry-After。参数错误、无效凭证或明确业务拒绝分别处理，禁止把未知状态当作有效。
- 这是一套会话租约接口。接入直接使用项目自己的 HTTP 客户端，无需管理 API Key、设备指纹、RSA 公钥或本地许可证文件。日志和错误信息不得输出完整授权码或租约凭证。

1. 申请席位 · POST /api/v1/floating-licenses/acquire
请求体：
{"authorization_code":"由用户在软件中输入","product_code":"固定的 PRODUCT_CODE","acquire_id":"UUID","device_name":"可选，供管理员识别"}
请求头：Authorization: Bearer <本次申请的租约凭证>
每次新会话生成随机 UUID 和 32 字节安全随机数。随机数用无填充的 Base64 URL 编码作为租约凭证，保存在当前进程。申请请求超时，重试沿用同一 UUID 和凭证。
VALID 返回 lease_id、server_time、expires_at、renew_interval_seconds 和 seat_usage。SEATS_FULL 返回 seat_usage。码或产品不匹配返回 NOT_MATCHED。锁定、过期和尚未生效等状态要分别提示。

2. 续租席位 · POST /api/v1/floating-licenses/renew
请求体：
{"lease_id":"申请返回的租约 ID","renewal_sequence":1,"include_seat_usage":false}
请求头继续携带原租约凭证。第一次续租的序号为 1，每次新续租递增，同一次重试沿用原序号。避免发送并行续租。VALID 返回最新租约截止时间与下一次续租间隔。include_seat_usage 为 true 时可同时刷新统计。
明确返回 REVOKED、EXPIRED、LOCKED、NOT_YET_VALID 或 HTTP 401 时，立即停用授权功能并尝试归还。撤销后不要自动重新占席。

3. 归还席位 · POST /api/v1/floating-licenses/release
请求体：{"lease_id":"当前租约 ID"}
请求头继续携带原租约凭证。先停用授权功能再归还。RELEASED 表示已归还，重复归还允许。失联或程序崩溃时，由服务端在租约过期后回收。

4. 查询席位 · POST /api/v1/floating-licenses/seat-usage
请求体：{"authorization_code":"运行时输入的授权码","product_code":"固定的 PRODUCT_CODE"}
查询无需租约凭证。码与产品匹配时，seat_usage 返回 total_seats、occupied_seats、available_seats 和 as_of。NOT_MATCHED 不携带统计。
统计是查询时的快照，不会占席。可用数大于 0 时仍需申请成功才可使用。

租约生命周期
- 根据 server_time 和 expires_at 计算剩余时长。用请求发出时的本地计时点计算截止期限，保守计入网络耗时；恢复休眠时先检查期限，不依赖本地墙钟回拨来延长使用权。
- 正常运行按服务端返回的 renew_interval_seconds 调度下一次续租。网络错误、429 或 5xx 时，在最后一次已确认的截止之前允许已有会话继续运行，采用退避与抖动重试。失败和查询结果都不能延长租约。
- 到期仍无法续租时停用授权功能。过期会话若要继续使用，须联网发起新申请。重启不能复用上一进程的租约。退出、停用或撤销后丢弃迟到的旧响应。
</floating_license_protocol>
```

## 第二段 · 业务提示词模板

### 模板 A · 最小浮动授权接入 {#template-a}

适合先实现共享席位，无需单独开发席位面板。

```text
<business_requirement>
场景：给软件接入浮动授权
PRODUCT_CODE=<产品编码>
PROTECTED_FEATURES=<整款软件或具体付费功能>
AUTHORIZATION_CODE_STORAGE=<沿用项目的本地安全存储方式，如已有>

先阅读当前项目的启动流程、功能入口、配置、日志和退出逻辑，再按上面的浮动授权协议实现。
1. 首次使用时提供授权码输入。进入受保护功能前申请席位，成功后放行。同一进程的多个功能入口共用该运行会话的有效租约。
2. 使用期间根据返回值定时续租。为首次申请失败、席位满、断网宽限和明确撤销提供可区分的提示。租约到期未续上时保护好用户现有数据并关闭授权功能。
3. 正常退出时尝试归还。使用项目现有的任务调度和 HTTP 层。归还失败按租约自动到期处理。
4. 用模拟响应验证席位满、申请重试、续租重试、撤销、离线到期及退出归还。
</business_requirement>
```

### 模板 B · 席位占用与手动归还 {#template-b}

已有模板 A 的流程时，可以把下面这段提示词追加给 AI。

```text
<business_requirement>
场景：在授权界面展示浮动席位，并允许用户主动结束本次使用
1. 打开授权面板或用户点击刷新时，调用 POST /api/v1/floating-licenses/seat-usage。显示总席位数、已占用数和可申请数，例如“已占用 2 / 3 席，剩余 1 席”。
2. 申请响应附带 seat_usage 时直接更新界面。满席时提示用户等有空位后重试。查询失败显示获取失败，避免把失败显示为零占用。
3. 查询只更新展示。是否放行受保护功能，仍由当前会话的申请或续租结果决定。
4. 当前会话持有租约时显示“释放当前席位”。用户确认后先停用授权功能并停止续租，再用本会话的 lease_id 和租约凭证调用 POST /api/v1/floating-licenses/release。成功后刷新席位统计。若网络异常导致归还未确认，提示可以重试，席位最迟在原租约到期时回收。
</business_requirement>
```

### 管理员撤销其他会话

厂商管理员可以在雪松后台的授权详情撤销指定会话。管理接口为 `PUT /api/v1/authorization-codes/:id/leases/:lease_id/revoke`，需要管理端登录和授权修改权限。撤销会立即禁止续租，席位在客户端停用并归还后腾出。失联时等原租约到期。

客户端的授权码用于申请和查询席位，归还时使用本会话的租约凭证。席位统计只返回数量，撤销其他会话应在管理端操作。

## 接入验收

- 配置 1 席。第一个会话成功后，第二个应看到满席。第一个归还后，第二个重新申请应成功。
- 同一申请重试返回同一租约。同一续租请求重试不会再次延长到期时间。
- 模拟断网。已占席会话可以用到原截止，新的会话须联网申请。到期未续上时应停用授权功能。
- 测试撤销。客户端收到明确拒绝后停用并尝试归还，无需等到离线时长走完。
- 测试错产品编码和无效凭证。日志不暴露授权码或租约凭证。
