# credit-china-report 技能

从信用中国(creditchina.gov.cn)下载企业信用信息报告PDF，自动将PDF逐页转为高清PNG图片（200 DPI，适合插入Word标书），并将PDF和图片打包发送到当前飞书用户自己的账号。

## 一键安装

### 方式一：从本地安装

1. 将整个 `credit-china-report` 文件夹复制到本地
2. 运行：

```bash
npx skills add ./credit-china-report -g -y
```

### 方式二：从 GitHub 安装

```bash
npx skills add lurong0905/credit-china-report -g -y
```

### 安装参数说明

- `-g`：全局安装（所有项目可用）
- `-y`：跳过确认提示
- `--copy`：复制文件而非软链接（推荐，避免源文件移动后失效）

完整命令（推荐）：

```bash
npx skills add lurong0905/credit-china-report -g -y --copy
```

## 使用方法

安装后，在豆包/飞书中说以下任意一句话即可触发：

- "下载信用报告"
- "信用中国下载"
- "下载企业信用报告"
- "下载信用信息报告"

默认下载"江苏道众能源科技有限公司"的报告，自动逐页转为PNG图片，并将PDF和图片zip包发送给当前用户自己。也可以指定其他企业名称或接收方。

## 输出内容

1. **PDF原文件**：企业信用信息报告
2. **逐页PNG图片**：200 DPI高清，A4尺寸约1653×2339像素，按 page_01.png、page_02.png... 命名，可直接插入Word标书

## 前置要求

- 浏览器GUI环境（用于访问信用中国网站并处理验证码）
- lark-cli 已登录（用于获取用户信息和发送文件到飞书）
- Python3 + PyMuPDF（用于PDF转图片，未安装时自动用 pip3 install PyMuPDF）
