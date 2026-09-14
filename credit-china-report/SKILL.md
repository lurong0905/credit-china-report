---
name: credit-china-report
description: 从信用中国网站(creditchina.gov.cn)下载企业信用信息报告PDF，并自动将PDF逐页转为PNG图片（200 DPI，适合插入Word标书），最后将PDF和图片打包发送到当前飞书用户自己的账号。当用户说"下载信用报告"、"信用中国下载"、"下载企业信用报告"、"下载信用信息报告"时触发此技能。默认企业名称为"江苏道众能源科技有限公司"，默认发送给当前操作用户本人；用户可指定其他企业名称或飞书会话/用户。
---

# 信用中国报告下载

从信用中国官网下载企业信用信息报告PDF，自动将PDF逐页转为高清PNG图片（方便插入Word标书），并将PDF和图片打包发送到飞书（默认发给当前用户自己）。

## 前置条件
- 浏览器GUI可用（使用 open_url_in_browser / click / type / take_screenshot / Wait 等浏览器工具）
- lark-cli 可用（用于获取用户信息和发送文件到飞书）
- Python3 可用，且已安装 PyMuPDF（`import fitz`）；若未安装则用 `pip3 install PyMuPDF` 安装
- 用户已提供或确认企业名称

## 参数
| 参数 | 说明 | 默认值 |
|------|------|--------|
| 企业名称 | 要查询的企业全称 | 江苏道众能源科技有限公司 |
| 接收方 | 接收文件的飞书会话或用户 | 当前操作用户本人（自动获取） |
| 转图片 | 是否将PDF逐页转为PNG图片 | 是（200 DPI） |

用户未指定企业名称时使用默认值。用户可指定飞书群聊ID（oc_开头）或用户open_id（ou_开头）作为接收方；未指定时自动获取当前用户的open_id并发送给本人。

## 工作流程

### 步骤1：打开信用中国网站
使用 `open_url_in_browser` 打开 `https://www.creditchina.gov.cn/`。
若返回 HTTP 412 等错误但页面实际已渲染（截图可见页面内容），以截图为准继续操作，不要中断。

### 步骤2：搜索企业
1. 截图确认页面已加载
2. 点击右上角搜索框（placeholder 为"请输入主体名称或者统一社会信用代码"，位于页面顶部偏右，红色"搜索"按钮左侧）
3. 输入企业名称
4. 点击红色"搜索"按钮

### 步骤3：处理验证码（必须执行，不可跳过）
搜索后通常会弹出验证码对话框，包含：
- 验证码图片（4位字母数字混合，有干扰线）
- 输入框（placeholder "请输入验证码"）
- "看不清？换一张"链接
- "取消"和"验证"按钮

**操作方法：**
1. 等待验证码图片加载（可能需要2-3秒，先 Wait 再截图）
2. 截图后仔细识别验证码图片中的4位字符（注意区分大小写、0/O、1/l/I 等易混淆字符）
3. 点击验证码输入框，输入识别到的验证码
4. 点击红色"验证"按钮
5. 等待页面响应

**重要：**
- 验证码步骤不可省略。即使某次搜索没有弹出验证码（可能因会话缓存），也必须在流程中预留此步骤并截图确认是否弹出
- 若验证码识别错误，弹窗会刷新新的验证码图片，需重新识别并输入
- 若验证码图片模糊难以辨认，可点击"看不清？换一张"刷新验证码
- 连续2次识别失败时，请求用户协助识别

### 步骤4：点击搜索结果
验证通过后，搜索结果页面显示匹配的企业列表：
1. 等待结果加载（截图确认）
2. 点击第一个结果（蓝色链接文字，即企业全称）
3. 详情页在新标签页打开

### 步骤5：下载信用信息报告
1. 等待详情页完全加载（页面显示企业名称、统一社会信用代码、基础信息等）
2. 在页面中部偏右位置找到红色按钮"下载信用信息报告"（带下载图标）
3. 点击该按钮
4. 等待下载完成（约2.8MB，通常3-5秒）

### 步骤6：确认文件下载
下载的PDF文件可能保存在以下两个位置之一（以实际文件修改时间为准，选择最新生成的文件）：
- `/home/user/Downloads/{企业名称}.pdf`（2026-09 起浏览器默认下载目录，优先检查）
- `/sandboxdata/workspace/file/Downloads/`（旧目录）
验证方法：
```bash
ls -la --time-style=full-iso /home/user/Downloads/ /sandboxdata/workspace/file/Downloads/ 2>/dev/null
```
确认文件存在、大小约2.8MB、修改时间为最新（对比两个目录的同名文件，选时间最新的）。
也可点击浏览器右上角下载图标查看下载历史确认。

### 步骤7：PDF逐页转PNG图片（默认执行）
将下载的PDF按页转为高清PNG图片，方便逐页插入Word标书文档。

**转换方法（使用 PyMuPDF）：**
```python
import fitz, os

pdf_path = "/sandboxdata/workspace/file/Downloads/{企业名称}.pdf"
out_dir = "./{企业名称}_images"
os.makedirs(out_dir, exist_ok=True)

doc = fitz.open(pdf_path)
zoom = 200 / 72  # 200 DPI，适合打印和Word插入
mat = fitz.Matrix(zoom, zoom)

for i, page in enumerate(doc):
    pix = page.get_pixmap(matrix=mat, alpha=False)
    pix.save(os.path.join(out_dir, f"page_{i+1:02d}.png"))

doc.close()
```

**输出规格：**
- 格式：PNG（无损，文字清晰）
- 分辨率：200 DPI（A4页面输出约 1653×2339 像素）
- 命名：page_01.png、page_02.png……按页序排列
- 目录：当前工作目录下的 `{企业名称}_images/` 文件夹
- 典型大小：每页约2.8-3.0MB，12页约35MB

**备选方案（若 PyMuPDF 不可用）：**
```bash
pdftoppm -png -r 200 "/sandboxdata/workspace/file/Downloads/{企业名称}.pdf" "./{企业名称}_images/page"
```
输出文件名为 page-01.png、page-02.png……

**验证：**
```bash
ls -la "./{企业名称}_images/"
```
确认图片数量与PDF页数一致。

**重要——飞书上传大小限制兜底（实测必查）：**
200 DPI 的 PNG 单页约 2.6MB，12 页打包 zip 约 65MB，会超过飞书 IM 文件上传限制（HTTP 413 Request Entity Too Large，单文件上限约 25MB）。因此打包前先估算体积：
- 若 PNG 打包后 ≤ 20MB：直接打包 PNG 发送
- 若 PNG 打包后 > 20MB（12 页 A4 报告必然超限）：改用高质量 JPEG（jpg_quality=92，视觉与 PNG 几乎无差，12 页合计约 9MB），代码如下：
```python
for i, page in enumerate(doc):
    pix = page.get_pixmap(matrix=mat, alpha=False)
    pix.save(os.path.join(out_dir, f"page_{i+1:02d}.jpg"), jpg_quality=92)
```
本地保留 PNG 原片，飞书发送 JPEG 压缩包。

### 步骤8：打包图片并发送到飞书
1. 将PDF复制到当前工作目录：
```bash
cp "/sandboxdata/workspace/file/Downloads/{企业名称}.pdf" "./{企业名称}.pdf"
```

2. 将所有图片打包为zip：
```bash
cd 当前工作目录 && zip -r "{企业名称}_images.zip" "{企业名称}_images/"
```

3. 确定接收方：
   - **默认（发给自己）**：先获取当前用户的 open_id：
     ```bash
     lark-cli contact +get-user --as user
     ```
     从返回的 JSON 中提取 `data.user.open_id`（ou_开头），然后用 `--user-id` 发送：
     ```bash
     lark-cli im +messages-send --user-id {当前用户open_id} --file "./{企业名称}.pdf"
     lark-cli im +messages-send --user-id {当前用户open_id} --file "./{企业名称}_images.zip"
     ```
   - **用户指定了群聊**：使用 `--chat-id {oc_xxx}`
   - **用户指定了其他用户**：使用 `--user-id {ou_xxx}`

4. 确认每次发送返回 `"ok": true` 和 message_id，表示发送成功。

注意：lark-cli 的 `--file` 参数只接受当前工作目录的相对路径，不接受绝对路径。

## 异常处理
| 异常情况 | 处理方法 |
|----------|----------|
| 网站返回412错误 | 截图确认页面是否已渲染，若已渲染则继续 |
| 验证码不弹出 | 截图确认，若搜索结果直接显示则继续（会话可能已缓存），但不要假设一定不弹 |
| 验证码识别错误 | 重新截图识别新验证码，最多重试2次，仍失败则请求用户协助 |
| 搜索结果为空 | 告知用户未找到该企业，请确认企业名称是否正确 |
| 下载按钮点击无反应 | 等待5秒后检查下载目录；若仍无文件，刷新页面重试 |
| 文件下载不完整 | 检查文件大小（正常约2.8MB），异常则重新点击下载 |
| PyMuPDF未安装 | 执行 `pip3 install PyMuPDF` 安装；若安装失败则用 pdftoppm 备选方案 |
| 图片数量与页数不符 | 检查PDF是否加密或损坏，重新下载后再转换 |
| 发送图片zip报 HTTP 413 / 502 | 文件超过飞书IM上传上限（约25MB），改用 JPEG q92 重新生成并打包；502 且标记 retryable 可先重试一次 |
| 获取用户信息失败 | 检查 lark-cli 登录状态，重试一次；仍失败则请用户手动提供接收方ID |
| lark-cli发送失败 | 检查接收方ID是否正确、文件路径是否存在，重试一次 |

## 完成标准
- PDF文件已成功下载到本地
- PDF已逐页转为PNG图片（200 DPI），图片数量与页数一致
- PDF文件和图片zip包均已成功发送到飞书（返回 ok: true）
- 向用户报告企业名称、PDF页数/图片数量、文件大小和消息ID
