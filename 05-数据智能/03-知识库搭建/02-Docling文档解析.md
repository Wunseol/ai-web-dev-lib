# Docling文档解析

> **Docling文档解析**：IBM开源的高质量文档解析工具

> **官方文档**：[Docling Docs](https://docling-project.github.io/docling/)
> **GitHub**：[docling-project/docling](https://github.com/docling-project/docling)
> **最新版本**：v2.83.0
> **GitHub Stars**：37k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：Docling版本更新频繁，功能可能随版本变化。请以[官方文档](https://docling-project.github.io/docling/)为准。

📌 **版本要求**：
- Python >= 3.10
- docling >= 2.0

Docling是IBM开源的高质量文档解析工具，支持PDF、DOCX、PPTX等多种格式，解析效果好，保留文档结构和格式。

---

## 一、是什么

Docling（开源）是IBM开源的文档解析工具，能够将PDF、DOCX、PPTX等文档转换为结构化的Markdown或JSON格式，支持表格识别、OCR等功能。

### 应用场景

| 场景 | 说明 |
|------|------|
| 知识库文档处理 | 将企业文档转换为可检索的知识库 |
| 合同文档解析 | 提取合同中的关键信息 |
| 学术论文处理 | 解析PDF论文，提取结构和内容 |
| 报表数据提取 | 从PDF报表中提取表格数据 |

---

## 二、核心特点

| 特点 | 说明 |
|------|------|
| 高质量解析 | 保留文档结构和格式 |
| 多格式支持 | PDF、DOCX、PPTX、HTML等 |
| 表格识别 | 精准识别表格内容 |
| OCR支持 | 支持扫描件识别 |
| 开源免费 | IBM开源，可商用 |
| 导出格式 | Markdown、JSON、HTML |

---

## 三、安装部署

### 3.1 安装Docling

```bash
pip install docling
```

### 3.2 安装OCR支持（可选）

```bash
pip install docling[ocr]
```

### 3.3 安装深度学习后端

```bash
pip install docling[deep]
```

---

## 四、快速开始

### 4.1 解析PDF文档

```python
from docling.document_converter import DocumentConverter

converter = DocumentConverter()

result = converter.convert("document.pdf")

markdown = result.document.export_to_markdown()
print(markdown)
```

### 4.2 解析DOCX文档

```python
from docling.document_converter import DocumentConverter

converter = DocumentConverter()

result = converter.convert("document.docx")

json_data = result.document.export_to_dict()
print(json_data)
```

### 4.3 批量解析文档

```python
from docling.document_converter import DocumentConverter
from pathlib import Path

converter = DocumentConverter()

input_dir = Path("./documents")
output_dir = Path("./output")
output_dir.mkdir(exist_ok=True)

for doc_path in input_dir.glob("*.pdf"):
    result = converter.convert(str(doc_path))
    
    output_path = output_dir / f"{doc_path.stem}.md"
    markdown = result.document.export_to_markdown()
    
    with open(output_path, "w", encoding="utf-8") as f:
        f.write(markdown)
    
    print(f"已处理: {doc_path.name}")
```

---

## 五、核心功能详解

### 5.1 导出格式

**导出为Markdown**：

```python
from docling.document_converter import DocumentConverter

converter = DocumentConverter()
result = converter.convert("document.pdf")

markdown = result.document.export_to_markdown()
print(markdown)
```

**导出为JSON**：

```python
from docling.document_converter import DocumentConverter

converter = DocumentConverter()
result = converter.convert("document.pdf")

json_data = result.document.export_to_dict()

import json
print(json.dumps(json_data, indent=2, ensure_ascii=False))
```

**导出为HTML**：

```python
from docling.document_converter import DocumentConverter

converter = DocumentConverter()
result = converter.convert("document.pdf")

html = result.document.export_to_html()
print(html)
```

### 5.2 表格识别

```python
from docling.document_converter import DocumentConverter

converter = DocumentConverter()
result = converter.convert("report.pdf")

tables = result.document.tables

for i, table in enumerate(tables):
    print(f"\n--- 表格 {i+1} ---")
    
    df = table.export_to_dataframe()
    print(df)
```

### 5.3 提取文档结构

```python
from docling.document_converter import DocumentConverter

converter = DocumentConverter()
result = converter.convert("document.pdf")

for element in result.document.iterate_items():
    if hasattr(element, 'label'):
        print(f"类型: {element.label}")
        print(f"内容: {element.text[:100]}...")
        print("---")
```

### 5.4 OCR识别扫描件

```python
from docling.document_converter import DocumentConverter

converter = DocumentConverter()
result = converter.convert("scanned.pdf")

markdown = result.document.export_to_markdown()
print(markdown)
```

### 5.5 自定义解析选项

```python
from docling.document_converter import DocumentConverter, PdfFormatOption
from docling.datamodel.base_models import InputFormat
from docling.datamodel.pipeline_options import PdfPipelineOptions

pipeline_options = PdfPipelineOptions()
pipeline_options.do_ocr = True
pipeline_options.do_table_structure = True

converter = DocumentConverter(
    format_options={
        InputFormat.PDF: PdfFormatOption(pipeline_options=pipeline_options)
    }
)

result = converter.convert("document.pdf")
```

---

## 六、与RAG集成

### 6.1 转换为LangChain文档

```python
from docling.document_converter import DocumentConverter
from langchain_core.documents import Document

converter = DocumentConverter()
result = converter.convert("document.pdf")

markdown = result.document.export_to_markdown()

doc = Document(
    page_content=markdown,
    metadata={
        "source": "document.pdf",
        "format": "pdf"
    }
)

print(doc.page_content[:500])
```

### 6.2 分块处理

```python
from docling.document_converter import DocumentConverter
from langchain.text_splitter import RecursiveCharacterTextSplitter

converter = DocumentConverter()
result = converter.convert("document.pdf")

markdown = result.document.export_to_markdown()

text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50,
    separators=["\n\n", "\n", "。", "，", " "]
)

chunks = text_splitter.split_text(markdown)

print(f"文档分块数量: {len(chunks)}")
for i, chunk in enumerate(chunks[:3]):
    print(f"\n--- 块 {i+1} ---")
    print(chunk[:200])
```

### 6.3 构建知识库

```python
from docling.document_converter import DocumentConverter
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings
from pathlib import Path

converter = DocumentConverter()
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50
)

documents = []
input_dir = Path("./documents")

for doc_path in input_dir.glob("*.pdf"):
    result = converter.convert(str(doc_path))
    markdown = result.document.export_to_markdown()
    
    chunks = text_splitter.split_text(markdown)
    
    for i, chunk in enumerate(chunks):
        documents.append({
            "content": chunk,
            "metadata": {
                "source": doc_path.name,
                "chunk": i
            }
        })

print(f"总文档块数: {len(documents)}")
```

---

## 七、与其他工具对比

| 工具 | 特点 | 适用场景 |
|------|------|----------|
| Docling（开源） | IBM开源，表格识别强 | 企业文档处理 |
| Unstructured（开源） | 多格式支持，与LLM集成好 | RAG数据准备 |
| PyPDF2 | 简单PDF读取 | 基础PDF处理 |
| pdfplumber | 表格提取能力强 | PDF表格提取 |

---

## 八、常见问题

### 8.1 解析速度慢

**问题**：大型PDF文档解析速度慢

**解决方案**：
- 使用GPU加速
- 禁用不需要的功能（如OCR）
- 分批处理大文档

```python
from docling.datamodel.pipeline_options import PdfPipelineOptions

pipeline_options = PdfPipelineOptions()
pipeline_options.do_ocr = False

converter = DocumentConverter(
    format_options={
        InputFormat.PDF: PdfFormatOption(pipeline_options=pipeline_options)
    }
)
```

### 8.2 表格识别不准确

**问题**：复杂表格识别不准确

**解决方案**：
- 启用表格结构识别
- 调整识别参数

```python
from docling.datamodel.pipeline_options import PdfPipelineOptions

pipeline_options = PdfPipelineOptions()
pipeline_options.do_table_structure = True

converter = DocumentConverter(
    format_options={
        InputFormat.PDF: PdfFormatOption(pipeline_options=pipeline_options)
    }
)
```

---

## 九、学习资源

- [Docling GitHub](https://github.com/DS4SD/docling)
- [Docling官方文档](https://docling-project.github.io/docling/)
- [Docling示例](https://github.com/DS4SD/docling/tree/main/examples)

---

[← 上一篇](01-知识库搭建.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
