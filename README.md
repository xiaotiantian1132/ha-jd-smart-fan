# JD Smart 风扇版 —— 小京鱼（gw.smart.jd.com）实战接入

> **状态说明（2026-12-04）**：本仓库代码是 0.2.0 旧版（京东小家 / iOS A2 体系），**已停止维护，仅作存档**。
> 当前实际可用方案是 [`L1yp/jd-smart`](https://github.com/L1yp/jd-smart) v0.4.0 + 小京鱼 App（Android）抓票。
> 本 README 以**当前实测环境为准**，记录经真机验证的接入方法、参数获取与失效规律。旧代码请勿再用于新部署。

---

## 结论速查

| 项 | 正确做法 | 常见误区 |
|---|---|---|
| API 端点 | `gw.smart.jd.com` | `api.smart.jd.com` 用小京鱼 tgt 恒返回 `-4` |
| 抓凭证 | **真机 + CA 证书 + 代理抓包，免 root** | 以为 Flutter 抓不到、必须 root + Frida（已证伪） |
| `seg1` / `key` | **全局固定常量**，仓库已内置，不用抓 | 每次抓票都去找 key |
| `tgt`（A2） | 每次 App 登录变；请求头 `tgt:` 明文 | 以为藏在私有目录 / 内存，必须 hook |
| `device_md` | 每次请求实时算（含 `DAY_OF_YEAR`） | 写死导致次日失效 |
| 参数配套 | tgt 与 device_id / 机型 / 版本 / 系统档**整组配套** | 交叉混填（虽能通但不稳） |
| 自动续期 | **纯协议做不到** | 以为 `refreshA2` 能靠账号密码刷新 |

---

## 一、原理：tgt 在哪、为什么免 root

小京鱼 App（`com.jd.smart`，Android）每次调用 `gw.smart.jd.com` 的业务接口时，都会把登录票据
**明文放在 HTTP 请求头 `tgt:`** 里。这不是加密字段，也不需要读 App 私有目录或 hook 内存。

所以正确路径是：**让代理解密 HTTPS → 直接读请求头**。

```
真机（Android）──WiFi 代理──> 电脑上的 mitmproxy / Reqable（装了 CA 证书）──> 京东云端
                                   ↓
                          请求头 tgt: AAJ...  ← 明文，直接抄
```

**必须满足的两个条件**：

1. 电脑上跑代理（mitmproxy / Reqable），监听 `0.0.0.0:8080`（或 Reqable 默认端口）。
2. 真机安装该代理的 CA 证书（浏览器打开 `http://mitm.it` 下载安装，或在 Wi-Fi 高级设置里装）。
   - Android 7+ 若 App 只信任系统证书，需把 CA 装进系统证书区（这一步可能需要 recovery / adb root）；
   - 实测华为平板（MRX-AN19 / Android 12）装用户 CA 后代理即可解密，**未 root**。

---

## 二、真机免 root 抓票步骤（推荐，实测 30 分钟完成）

### 1. 电脑启动代理

mitmproxy 方案：

```bash
mitmdump -p 8080 --set block_global=false -s cap_tgt.py
```

`cap_tgt.py`（把带 tgt 的请求头追加到文件，本地留存）：

```python
from mitmproxy import http

def request(flow: http.HTTPFlow) -> None:
    tgt = flow.request.headers.get("tgt")
    if not tgt:
        return
    with open("tgt_capture.txt", "a", encoding="utf-8") as f:
        f.write(f"{flow.request.url}\n")
        for k, v in flow.request.headers.items():
            if k.lower() in ("tgt", "authorization", "app_identity",
                             "content-type", "user-agent"):
                f.write(f"  {k}: {v}\n")
        f.write("\n")
```

Reqable 方案：本机装好 CA、开系统代理，抓包后在请求列表直接筛选 `gw.smart.jd.com`，
点开任意一条「获取设备快照 / 家庭列表」请求，复制 `tgt` 头即可。

### 2. 真机配置

1. 手机/平板连上与电脑同一局域网的 Wi-Fi。
2. Wi-Fi 高级设置 → 代理设为「手动」，主机名 = 电脑内网 IP，端口 = 8080。
3. 浏览器打开 `http://mitm.it` → 下载安装 Android 证书（或 Reqable 提供的证书）。
4. 确认系统设置里 CA 已启用（用户证书 / 系统证书视机型而定）。

### 3. 触发请求、读取凭据

1. 打开小京鱼 App，**正常登录**（这一步很关键：抓到的票必须来自登录后的会话）。
2. 进入设备列表页，点开一台设备（让 App 发出 `getDeviceSnapshot_v1` 等请求）。
3. 在代理里找到 `POST https://gw.smart.jd.com/c/service/...` 的请求，从请求头抄下：

| 字段 | 位置 | 示例 |
|---|---|---|
| `tgt` | HTTP 头 `tgt:` | `AAJ...`（长串，**敏感，勿公开**） |
| `seg1` | 头 `authorization: smart <seg1>:::...` 第一段 | 固定常量，见下 |
| `device_id` | URL query `device_id=` | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` |
| `hard_platform` | URL query `hard_platform=` | 如 `MRX-AN19` |
| `app_version` | URL query `app_version=` | 如 `7.3.0` |
| `plat_version` | URL query `plat_version=` | 如 `12` |
| `channel` | URL query `channel=` | `jd` |
| `plat` | URL query `plat=` | `Android` |

4. **整组配套**：这 5 个值（tgt + device_id + hard_platform + app_version + plat_version）
   必须来自**同一次抓包、同一台设备**。交叉混填实测虽能通，但服务端按会话裁决，不推荐。

### 4. 固定常量（无需抓）

所有账号、所有设备通用，仓库已内置：

```
seg1 = a188caaf009839ba200bb55bb8fa38407a595c2a
key  = e685c8d1daa7e4dec8821a3df41c0b34a56db779
channel = jd
plat    = Android
```

`key` 是 `HmacSHA1` 密钥，签名用；它藏在 App 私有目录且每安装随机生成，
但**同一套 g.w 业务接口的 key 是全局固定值**，无需每设备抓。

---

## 三、签名算法（已验证）

```
device_md = md5("Android" + app_version + hard_platform + plat_version + ":" + DAY_OF_YEAR)
seg2      = Base64( HmacSHA1( key, device_md + "postjson_body" + body + ts + seg1 + device_md ) )
Authorization: smart <seg1>:::<seg2>:::<ts>
```

- `DAY_OF_YEAR` = 当天是当年第几天（Asia/Shanghai），**必须每次请求现算**。
- `ts` = UTC+8 墙上时钟 + `Z` 后缀，例如 `2026-12-04T11:14:20.123Z`。
- `body` = 紧凑 JSON，键序固定：`{"json":{"feed_id":<int>,"version":"2.0","digest":""}}`
- 签名只覆盖 body，**不含 query**；所以 `device_id` 放 query 即可。

> ⚠️ 关于 `DAY_OF_YEAR`：早期文档称「tgt 没变却次日失效」的根因是日期滚动。
> 实测当前集成一直实时计算，仍会在特定条件下失效——真正原因是**重新登录顶号**或
> **服务端会话回收**。日期滚动只是写死签名的插件会挂的原因，不是全部。

---

## 四、接口清单

全部走 `https://gw.smart.jd.com`，POST，携带上述头：

```
家庭列表   /s/service/getHousesAndRooms                    body: {}
设备列表   /c/service/devmanager/v2/getDevicesAndCategory   body: {"houseId":"<id>"}
状态快照   /c/service/integration/v1/getDeviceSnapshot_v1
下发控制   /c/service/integration/v1/controlDevice_v1
```

快照 body：`{"json":{"feed_id":<int>,"version":"2.0","digest":""}}`

返回 `{"status":0,...}` 即票据有效；`status=-4` 表示票据失效或端点/参数错配。

---

## 五、Home Assistant 部署

1. 安装 [`L1yp/jd-smart`](https://github.com/L1yp/jd-smart) v0.4.0（HACS 自定义仓库或手动拷贝）。
2. 设置 → 添加集成 → 搜索「JD Smart 小京鱼」。
3. 填入第二节抓到的整组参数 + 固定常量。
4. 设备发现后勾选风扇等实体，重启 HA。

> 本仓库 0.2.0 旧代码走的是 `api.smart.jd.com` + iOS A2 体系，**不适用于小京鱼 tgt**，请勿混用。

---

## 六、票据寿命与失效规律（实测）

| 失效类型 | 原因 | 应对 |
|---|---|---|
| 同设备重新登录顶号 | 在该设备重新登录 App → 服务端作废该设备的旧票 | 用新票更新 HA |
| 会话自然回收 | 长时间无活动，服务端按会话裁决（实测约 21h 一例） | 重抓或换另一台设备的票 |
| 参数错配 | 换了抓票设备却沿用旧参数档 | 整组一起换 |

- 不同设备的票可**同时有效**：实测平板 + 模拟器两组 tgt 同时 `status=0`，
  一台设备重登只顶掉该设备的票，不影响另一台。
- 但样本时间尚短，不能保证长期互不影响；建议保持一组在用、一组应急。
- `wj_sid_expire_time = 7776000000 ms = 90 天` 是 App 配置里的旁证，**不等于实测寿命**。

**纯协议自动续期做不到**：登录请求 `applogin` 全程加密（非标准算法组合 + 密钥派生），
登录链路有 jcap 滑块风控；即便破解密文，`refreshToken` 自身也有有效期，到期仍需账号密码重登。
所以务实方案是：**票据真失效时，真机免 root 抓一次新票（30 分钟内可完成）**。

---

## 七、自检

抓到新票后，先用命令行只读验证（不控制设备），确认所有参数配套：

```bash
python query_device.py --selftest     # 签名算法离线自检
python query_device.py --tgt <新票> --device-id <id> --feed-id <feed>
```

`status=0` 且能读到 `Power/Wind/Mode` 等 stream，即可填进 HA。

---

## 安全

- 集成本身不含任何密钥，凭据全部由用户自己填入。
- **不要把真实 tgt / device_id / pin 提交到 GitHub 或发到公开渠道**；提 issue 时请打码。
- 抓包文件 `tgt_capture.txt`、`*.db`、`jd_smart_secrets.json` 已加入 `.gitignore`。

---

## 致谢与许可

- 协议与签名算法逆向：感谢 [`L1yp/jd-smart`](https://github.com/L1yp/jd-smart) 作者。
- 旧版基础：[`orangeboyChen/ha-jd-smart`](https://github.com/orangeboyChen/ha-jd-smart)（MIT）。
- 本仓库保留 MIT License；旧代码仅作历史存档。
