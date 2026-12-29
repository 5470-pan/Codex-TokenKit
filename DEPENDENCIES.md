# TokenKit v1.5 相依套件授權盤點（Windows x64）

本表依兩份鎖版清單與已安裝 wheel 的 METADATA、授權檔整理。PDF 12 筆、Headroom 81 筆，合併 91 個名稱及版本。連結供查閱各版發行資料。結論適用於同一法人內、員工在本機使用未修改套件。未稽核每個二進位內嵌庫、商業合約或企業自行加裝的外掛，不是整包對外再授權。

## 安裝與分享

- 只分享本版安裝 ZIP。不要把已建立的環境、快取或執行檔重新打包。公開下載安裝器與公開散布其安裝成果涉及不同的授權義務。
- [PyMuPDF 2.3](https://pypi.org/project/PyMuPDF/2.3/) 由 read.py 直接匯入。[Artifex](https://artifex.com/licensing) 提供 [AGPL v3](https://www.gnu.org/licenses/agpl-3.0.html) 或商業授權。AGPL 允許商業使用。同一法人內本機執行通常不要求向公眾公開內部文件。對外提供整合程式須評估整體作品、相容授權、聲明及對應原始碼義務。修改版經網路提供互動須注意第 13 條。分開下載不能排除整合程式的義務。公開的 read.py 與上游技能授權範圍也須分別判斷。若無法滿足條件，請先向 Artifex 取得涵蓋使用與散布情境的商業授權。未確認前請勿作為閉源產品、跨法人部署或網路服務使用。
- pymupdf-layout 和 pymupdf4llm 的 2.3 版 METADATA 自述為空白相容套件，實作已併入 PyMuPDF。未列獨立授權，僅由使用端取得，不建議單獨鏡像。
- [MPL 2.0](https://www.mozilla.org/en-US/MPL/2.0/FAQ/) 涉及檔案層級義務。公開發行執行版須告知取得對應 MPL 原始碼的方式，保留聲明，受涵蓋檔案的修改亦依 MPL 提供。
- MIT、BSD、PSF、CNRI、Zlib 等依各條款保留版權、許可與免責聲明，注意修改標示及禁止背書規定。[Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) 另須附授權、保留適用 NOTICE、標示修改。AND 表示同時遵守，OR 可選其一。再散布 wheel 前另核對附帶庫與 NOTICE。Headroom 含 NOTICE。LiteLLM 僅評估 MIT 部分，未發現該環境有 litellm/enterprise 目錄，[企業功能](https://docs.litellm.ai/docs/enterprise) 另計。
- [RTK OSS 1.4.0](https://github.com/rtk-ai/rtk/releases/tag/v1.4.0) 附 Apache 2.0。可內用及依條款再散布，本版改由官方下載。舊提交仍可能含原執行檔。[uv](https://docs.astral.sh/uv/reference/policies/license/) 為 MIT 或 Apache 2.0，缺少時下載 0.14.0。[Python 3.13](https://docs.python.org/3.13/license.html) 依 PSF 及附帶授權，可內用及依條款再散布。[uv 管理的 Python](https://docs.astral.sh/uv/guides/install-python/) 來自 Astral python-build-standalone，散布完整建置須另查其附帶元件。三者均未放入新 ZIP。
- 三個技能的上游 MIT 聲明隨包保留。cheap-scan1 為本機改寫版。此說明不授予其他程式或衍生作品的權利。Windows、PowerShell、系統 curl、既有 Codex 及帳號由使用者依原條款取得，沒有隨包提供。

## 逐項判讀

| 套件及版本 | 環境 | 發行資料授權 | 公司內用 | 公開再散布原套件 |
|---|---|---|---|---|
| [aiohappyeyeballs==2.7.1](https://pypi.org/project/aiohappyeyeballs/2.7.1/) | headroom | PSF-2.0 | 可 | 可，遵守所列條款 |
| [aiohttp==3.14.5](https://pypi.org/project/aiohttp/3.14.5/) | headroom | Apache-2.0 AND MIT | 可 | 依條款，注意 NOTICE 及修改標示 |
| [aiosignal==1.4.0](https://pypi.org/project/aiosignal/1.4.0/) | headroom | Apache 2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [annotated-types==0.9.0](https://pypi.org/project/annotated-types/0.9.0/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [anyio==4.16.0](https://pypi.org/project/anyio/4.16.0/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [ast-grep-cli==0.51.4](https://pypi.org/project/ast-grep-cli/0.51.4/) | headroom | MIT License | 可 | 可，遵守所列條款 |
| [attrs==26.1.0](https://pypi.org/project/attrs/26.1.0/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [boto3==1.45.8](https://pypi.org/project/boto3/1.45.8/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [botocore==1.45.8](https://pypi.org/project/botocore/1.45.8/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [cachetools==7.3.6](https://pypi.org/project/cachetools/7.3.6/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [certifi==2026.11.20](https://pypi.org/project/certifi/2026.11.20/) | headroom | MPL-2.0 | 可 | 附 MPL 源碼取得資訊及聲明 |
| [cffi==2.1.1](https://pypi.org/project/cffi/2.1.1/) | headroom | MIT-0 | 可 | 可，遵守所列條款 |
| [charset-normalizer==3.5.3](https://pypi.org/project/charset-normalizer/3.5.3/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [click==8.5.1](https://pypi.org/project/click/8.5.1/) | headroom | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [colorama==0.4.6](https://pypi.org/project/colorama/0.4.6/) | headroom | BSD License | 可 | 可，遵守所列條款 |
| [cryptography==51.0.1](https://pypi.org/project/cryptography/51.0.1/) | headroom | Apache-2.0 OR BSD-3-Clause | 可 | 依條款，注意 NOTICE 及修改標示 |
| [fastuuid==0.14.0](https://pypi.org/project/fastuuid/0.14.0/) | headroom | BSD License | 可 | 可，遵守所列條款 |
| [filelock==4.7.0](https://pypi.org/project/filelock/4.7.0/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [flatbuffers==26.12.11](https://pypi.org/project/flatbuffers/26.12.11/) | pdf | Apache 2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [frozenlist==1.8.0](https://pypi.org/project/frozenlist/1.8.0/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [fsspec==2026.9.0](https://pypi.org/project/fsspec/2026.9.0/) | headroom | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [h11==0.16.0](https://pypi.org/project/h11/0.16.0/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [h2==4.4.1](https://pypi.org/project/h2/4.4.1/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [headroom-ai==0.46.0](https://pypi.org/project/headroom-ai/0.46.0/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [hf-xet==1.8.2](https://pypi.org/project/hf-xet/1.8.2/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [hpack==4.2.0](https://pypi.org/project/hpack/4.2.0/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [httpcore2==2.18.2](https://pypi.org/project/httpcore2/2.18.2/) | headroom | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [httpcore==1.0.9](https://pypi.org/project/httpcore/1.0.9/) | headroom | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [httpx2==2.18.2](https://pypi.org/project/httpx2/2.18.2/) | headroom | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [httpx==0.29.0](https://pypi.org/project/httpx/0.29.0/) | headroom | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [huggingface-hub==2.8.0](https://pypi.org/project/huggingface-hub/2.8.0/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [hyperframe==6.2.1](https://pypi.org/project/hyperframe/6.2.1/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [idna==3.22](https://pypi.org/project/idna/3.22/) | headroom | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [importlib-metadata==8.9.0](https://pypi.org/project/importlib-metadata/8.9.0/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [jinja2==3.1.6](https://pypi.org/project/jinja2/3.1.6/) | headroom | BSD License | 可 | 可，遵守所列條款 |
| [jiter==0.21.0](https://pypi.org/project/jiter/0.21.0/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [jmespath==1.1.0](https://pypi.org/project/jmespath/1.1.0/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [jsonschema-specifications==2025.9.1](https://pypi.org/project/jsonschema-specifications/2025.9.1/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [jsonschema==4.26.0](https://pypi.org/project/jsonschema/4.26.0/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [litellm==1.115.1](https://pypi.org/project/litellm/1.115.1/) | headroom | MIT | 僅開源部分 | 僅 MIT 部分 |
| [markdown-it-py==4.4.0](https://pypi.org/project/markdown-it-py/4.4.0/) | headroom | MIT License | 可 | 可，遵守所列條款 |
| [markupsafe==3.0.4](https://pypi.org/project/markupsafe/3.0.4/) | headroom | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [mcp-types==2.4.1](https://pypi.org/project/mcp-types/2.4.1/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [mcp==2.4.1](https://pypi.org/project/mcp/2.4.1/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [mdurl==0.1.2](https://pypi.org/project/mdurl/0.1.2/) | headroom | MIT License | 可 | 可，遵守所列條款 |
| [multidict==7.3.0](https://pypi.org/project/multidict/7.3.0/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [networkx==3.7](https://pypi.org/project/networkx/3.7/) | pdf | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [numpy==2.5.5](https://pypi.org/project/numpy/2.5.5/) | pdf | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 | 可 | 可，遵守所列條款 |
| [onnxruntime==1.32.0](https://pypi.org/project/onnxruntime/1.32.0/) | pdf | MIT License | 可 | 可，遵守所列條款 |
| [openai==3.76.1](https://pypi.org/project/openai/3.76.1/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [opentelemetry-api==1.45.3](https://pypi.org/project/opentelemetry-api/1.45.3/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [packaging==26.4](https://pypi.org/project/packaging/26.4/) | pdf/headroom | Apache-2.0 OR BSD-2-Clause | 可 | 依條款，注意 NOTICE 及修改標示 |
| [propcache==0.5.4](https://pypi.org/project/propcache/0.5.4/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [protobuf==7.37.1](https://pypi.org/project/protobuf/7.37.1/) | pdf | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [psutil==7.2.2](https://pypi.org/project/psutil/7.2.2/) | pdf | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [pycparser==3.12](https://pypi.org/project/pycparser/3.12/) | headroom | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [pydantic-core==2.50.5](https://pypi.org/project/pydantic-core/2.50.5/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [pydantic-settings==2.16.4](https://pypi.org/project/pydantic-settings/2.16.4/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [pydantic==2.14.4](https://pypi.org/project/pydantic/2.14.4/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [pygments==2.21.1](https://pypi.org/project/pygments/2.21.1/) | headroom | BSD-2-Clause | 可 | 可，遵守所列條款 |
| [pyjwt==2.15.1](https://pypi.org/project/pyjwt/2.15.1/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [pymupdf-layout==2.3](https://pypi.org/project/pymupdf-layout/2.3/) | pdf | 未列明（空包） | 由 PyPI 取得，權利未明 | 暫不散布 |
| [pymupdf4llm==2.3](https://pypi.org/project/pymupdf4llm/2.3/) | pdf | 未列明（空包） | 由 PyPI 取得，權利未明 | 暫不散布 |
| [pymupdf==2.3](https://pypi.org/project/pymupdf/2.3/) | pdf | Dual Licensed - GNU AFFERO GPL 3.0 or Artifex Commercial License | 依 AGPL 或商約 | 須滿足 AGPL 或另獲授權 |
| [python-dateutil==4.0.0](https://pypi.org/project/python-dateutil/4.0.0/) | headroom | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [python-dotenv==1.2.5](https://pypi.org/project/python-dotenv/1.2.5/) | headroom | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [python-multipart==0.0.37](https://pypi.org/project/python-multipart/0.0.37/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [pywin32==312](https://pypi.org/project/pywin32/312/) | headroom | PSF | 可 | 可，遵守所列條款 |
| [pyyaml==6.0.5](https://pypi.org/project/pyyaml/6.0.5/) | pdf/headroom | MIT | 可 | 可，遵守所列條款 |
| [referencing==0.37.0](https://pypi.org/project/referencing/0.37.0/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [regex==2026.12.31](https://pypi.org/project/regex/2026.12.31/) | headroom | Apache-2.0 AND CNRI-Python | 可 | 依條款，注意 NOTICE 及修改標示 |
| [requests==2.34.2](https://pypi.org/project/requests/2.34.2/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [rich==15.0.0](https://pypi.org/project/rich/15.0.0/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [rpds-py==2026.12.2](https://pypi.org/project/rpds-py/2026.12.2/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [s3transfer==0.19.5](https://pypi.org/project/s3transfer/0.19.5/) | headroom | Apache License 2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [sniffio==1.3.1](https://pypi.org/project/sniffio/1.3.1/) | headroom | MIT OR Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [sse-starlette==5.0.0](https://pypi.org/project/sse-starlette/5.0.0/) | headroom | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [starlette==1.11.2](https://pypi.org/project/starlette/1.11.2/) | headroom | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [tabulate==0.10.0](https://pypi.org/project/tabulate/0.10.0/) | pdf | MIT | 可 | 可，遵守所列條款 |
| [tiktoken==0.14.0](https://pypi.org/project/tiktoken/0.14.0/) | headroom | MIT License | 可 | 可，遵守所列條款 |
| [tokenizers==0.23.3](https://pypi.org/project/tokenizers/0.23.3/) | headroom | Apache Software License | 可 | 依條款，注意 NOTICE 及修改標示 |
| [tomlkit==0.15.3](https://pypi.org/project/tomlkit/0.15.3/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [tqdm==4.70.2](https://pypi.org/project/tqdm/4.70.2/) | headroom | MPL-2.0 AND MIT | 可 | 附 MPL 源碼取得資訊及聲明 |
| [truststore==0.10.5](https://pypi.org/project/truststore/0.10.5/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [typing-extensions==4.16.0](https://pypi.org/project/typing-extensions/4.16.0/) | headroom | PSF-2.0 | 可 | 可，遵守所列條款 |
| [typing-inspection==0.4.5](https://pypi.org/project/typing-inspection/0.4.5/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [tzdata==2026.6](https://pypi.org/project/tzdata/2026.6/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [urllib3==2.8.1](https://pypi.org/project/urllib3/2.8.1/) | headroom | MIT | 可 | 可，遵守所列條款 |
| [uvicorn==0.58.0](https://pypi.org/project/uvicorn/0.58.0/) | headroom | BSD-3-Clause | 可 | 可，遵守所列條款 |
| [yarl==1.25.1](https://pypi.org/project/yarl/1.25.1/) | headroom | Apache-2.0 | 可 | 依條款，注意 NOTICE 及修改標示 |
| [zipp==4.1.2](https://pypi.org/project/zipp/4.1.2/) | headroom | MIT | 可 | 可，遵守所列條款 |
