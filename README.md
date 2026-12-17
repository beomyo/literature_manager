# 文献管理与分析系统（literature_manager）

集文献管理、全文检索、大模型辅助论文分析与知识图谱展示于一体的学术文献管理系统。系统支持用户上传 PDF / DOCX / CAJ 等格式的论文，由服务端自动完成格式转换与文本提取，调用大模型生成论文摘要、要点分析等结构化结果，并可将论文信息构建为知识图谱进行可视化浏览。

## 功能

- **用户与权限**：注册、登录、JWT 鉴权；普通用户只能查看和管理自己上传的论文，管理员拥有后台管理权限
- **论文上传与管理**：支持上传论文原件与附件；服务端自动处理 PDF、DOCX、CAJ 等格式转换
  - CAJ 转 PDF（caj2pdf / mutool）
  - PDF 转 DOCX（`pdf_converter.py` + `pdf2docx`）
  - PDF 转 TXT（`pdf_to_text.py` + PyMuPDF，扫描页调用 Tesseract OCR）
  - 支持文本入库与摘要结果写回 MySQL
- **关键词检索**：按关键词检索论文，结果中高亮显示匹配内容
- **大模型论文分析**：
  - 论文较长时调用单个模型分析，较短论文调用三个模型（2 个模型提取 + 1 个模型评判），并高亮最优结果
  - 生成短 / 中 / 长多版本摘要、研究动机、核心算法、实验环境 / 工具 / 数据 / 指标 / 结果、不足与展望、关键词等字段
  - 支持通义千问、Kimi、DeepSeek、讯飞星火等 OpenAI 兼容接口配置
- **知识图谱**：使用 `Neo4j + Neovis.js` 渲染论文知识图谱；重建图谱时先清除全部节点再重新创建，数据来源于 MySQL
- **Neo4j 嵌入展示**：通过 Nginx 反向代理 Neo4j Browser 后使用 iframe 嵌入页面，规避浏览器安全限制
- **后台管理**：公告管理、用户管理、论文管理
- **个人中心**：个人信息、修改密码、我的论文管理

## 技术栈

### 后端

- Java 15（`pom.xml` 中 Maven 编译级别为 15）、Spring Boot 2.5.9
- MyBatis 2.2.1、PageHelper 1.4.6
- MySQL 8（`mysql-connector-j` 8.2.0）
- Neo4j Java Driver 5.1.0
- Auth0 java-jwt、Hutool、OpenCSV、OkHttp / Unirest、Gson
- Python 辅助脚本：PyMuPDF、pytesseract、Pillow、pdf2docx
- Tesseract OCR（仓库 `springboot/tesseractOCR` 内置 Windows 版本）

### 前端

- Vue 2.7、Vue Router 3、Element UI
- Axios、ECharts、NeoVis.js、neo4j-driver

## 项目结构

```text
springboot/                         Spring Boot 后端（默认端口 9090）
  src/main/java/com/example/
    controller/                     用户、论文、公告、文件、页面接口
    service/                        业务逻辑（论文处理、大模型调用、任务服务等）
    mapper/                          MyBatis Mapper 接口
    entity/                         实体类
    utils/                          工具类
      bigmodel/                     大模型调用（QwenChat / QwenDoc / BigModelUtil）
      neo4jloader/                  知识图谱构建与 Neo4j 写入
      pdf2docx/ pdf2txt/            PDF 转换与 OCR 的 Python 脚本
      Caj2pdf/                      CAJ 转 PDF 工具
      txt2mysql/ result2mysql/      CNKI 文本解析与摘要入库
    resources/mapper/               MyBatis XML
  tesseractOCR/                     Windows 版 Tesseract OCR 及依赖库
vue/                                Vue 前端（开发端口 8080）
  src/views/front/                  前台页面（首页、论文详情、上传、图谱等）
  src/views/manager/                管理后台页面
  dist/                             已构建的前端产物
files/                              README 截图与示例文件
log/                                日志目录
```

## 快速开始

### 1. 环境准备

- JDK 15、Maven
- MySQL 8
- Neo4j（含 Neo4j Browser）
- Node.js（仅重新构建前端时需要）
- Python 3 及依赖：

```bash
pip install pymupdf pytesseract pillow pdf2docx
```

Windows 可直接使用仓库内置的 `springboot/tesseractOCR`；其他系统需自行安装 Tesseract OCR 并在配置中修改路径。

### 2. 数据库与配置

- 在 MySQL 中创建数据库 `manager`，按实体类与 `springboot/src/main/resources/mapper/*.xml` 准备表结构（仓库未附带建表 SQL）
- 修改 `springboot/src/main/resources/application.yml` 中的 MySQL 地址、用户名和密码
- 修改 `springboot/src/main/java/com/example/utils/Config.java`：
  - MySQL / Neo4j 连接信息（默认 `bolt://localhost:7687`，`neo4j / 12345678`）
  - 大模型 API Key：`QWEN_API_KEY`、`KIMI_API_KEY`、`DEEPSEEK_API_KEY`、`SPARK_API_KEY`
  - 文件路径：`UPLOAD_PATH`、`CAJ2PDF_CONVERTER_EXE`、`CAJ2PDF_MUTOOL_EXE`、`PDF2DOCX_PY_SCRIPT`、`PDF2TXT_PY_SCRIPT`、`OCR_PATH`、`LOG_PATH`（原项目为 `E:\manager\...`，需改为本机实际路径）

### 3. 启动后端

```bash
cd springboot
mvn spring-boot:run
```

后端默认监听 `http://localhost:9090`。

### 4. 启动前端

```bash
cd vue
npm install
```

仓库已包含构建产物 `vue/dist`。当前 `package.json` 未配置 `dev/build` 脚本与 `@vue/cli-service`，如需开发模式，可安装 Vue CLI 后添加 `vue-cli-service serve` / `vue-cli-service build` 脚本，并修改 `.env.development` 中的 `VUE_APP_BASEURL`（默认 `http://localhost:9090`）；生产环境 `.env.production` 中的地址目前为 `http://:9090`，部署前需改为实际后端地址。

### 5. Neo4j 与反向代理

- 启动 Neo4j 服务，并在 `Graph.vue` 中确认 `bolt://localhost:7687`、用户名和密码配置
- Neo4j Browser 默认地址为 `http://localhost:7474`，由于原生页面无法直接以 iframe 嵌入，项目中使用 Nginx 将 Neo4j 反向代理到 `http://localhost:8088/neo4j/browser/`（见 `vue/src/views/front/Neo4jView.vue`），需按实际环境配置 Nginx

## 功能截图

### 登录注册

![登录注册](files/2025-03-13_11-02-27.jpg)

### 关键词检索

关键词检索，搜索结果可高亮显示

![关键词检索](files/2025-03-13_11-01-17.jpg)

### 论文详情与大模型分析

具体论文详情，原件和附件来自用户，PDF 和 DOCX 由服务器处理转换得到，调用 Python 库实现。

论文过长时会调用单个模型，较短论文调用三个模型（2 个模型提取 + 1 个模型评判），并高亮最优结果。

![论文详情](files/2025-03-13_11-01-46.jpg)

### 知识图谱

知识图谱使用 Neovis.js 渲染，重建图谱会先清除全部节点再重新创建，数据来自 MySQL。

![知识图谱](files/2025-03-13_11-01-56.jpg)

### 论文上传

![论文上传](files/2025-03-13_11-02-00.jpg)

### Neo4j 嵌入

嵌入 Neo4j 时由于安全性无法直接使用 iframe 标签，采用 Nginx 反向代理 Neo4j，再将代理后的地址嵌入以解除限制。

![Neo4j 嵌入](files/2025-03-13_11-02-11.jpg)

### 用户论文信息管理

用户论文信息管理，只能看到自己上传的论文。

![用户论文管理](files/2025-03-13_11-02-17.jpg)

### 管理员后台

管理员后台，包含公告、用户、论文管理。

![管理员后台](files/2025-03-13_11-02-37.jpg)
