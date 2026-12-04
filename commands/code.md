## 🎬 视频演示

点击下方封面观看完整教程：

[![Watch Video](https://img.youtube.com/vi/p4J8rEOBcWQ/maxresdefault.jpg)](https://www.youtube.com/watch?v=p4J8rEOBcWQ)

[▶ 点击观看完整视频](https://www.youtube.com/watch?v=p4J8rEOBcWQ)




## **1. Kaggle 官方网站**

[https://www.kaggle.com/](https://www.kaggle.com/?utm_source=chatgpt.com)

## **2. 查询 CPU 信息**

```
!lscpu
```

## **3. 查询内存信息**

```
!free -h
```

## **4. 查询磁盘剩余空间**

```
!df -h
```

## **5. 查询 NVIDIA 显卡详细信息**

```
!nvidia-smi
```

## **6. 简洁查询 NVIDIA 显卡信息**

```
!nvidia-smi --query-gpu=index,name,memory.total,memory.used,utilization.gpu --format=csv
```

## **7. 查询 CUDA 版本**

```
!nvcc --version
```

## **8. 克隆 llama.cpp 源码仓库（不推荐）**

不推荐使用源码安装方式，建议使用后面的一键安装脚本。

```
!git clone --depth 1 https://github.com/ggml-org/llama.cpp /tmp/llama.cpp
```

## **9. 编译 llama.cpp 源码（不推荐）**

配合克隆源码后的编译命令，推荐使用后面的一键安装脚本。

```
%%bash

cd /tmp/llama.cpp

cmake -B build \
  -DGGML_CUDA=ON \
  -DCMAKE_CUDA_ARCHITECTURES=75 \
  -DCMAKE_BUILD_TYPE=Release

cmake --build build \
  --config Release \
  -j4 \
  --target llama-cli llama-server
```

## **10. 检查 llama.cpp 是否编译成功（不推荐）**

```
%%bash

ls -lh /tmp/llama.cpp/build/bin/llama-cli
ls -lh /tmp/llama.cpp/build/bin/llama-server
```

## **11. llama.cpp 一键安装脚本（推荐）**

```
!curl -LsSf https://llama.app/install.sh | sh
```

## **12. 查询 Llama 版本号**

```
!~/.llama-app/llama --version
```

## **13. 使用 Llama 查询显卡设备**

```
!~/.llama-app/llama cli --list-devices
```

## **14. 使用 wget 下载大语言模型（不推荐）**

推荐使用后面的 Hugging Face 客户端下载脚本。

```
%%bash

mkdir -p /tmp/models

wget -c \
  https://huggingface.co/Xylolabs/Qwen3.8-27B-GGUF/resolve/main/Qwen3.8-27B-Q4_K_M.gguf \
  -O /tmp/models/Qwen3.8-27B-Q4_K_M.gguf
```

## **15. 使用 Hugging Face 客户端下载模型（推荐）**

```
REPO = "unsloth/Qwen3.8-27B-GGUF"MODEL_DIR = "/tmp/models"F_MODEL = "Qwen3.8-27B-UD-Q4_K_XL.gguf"F_MMPROJ = "mmproj-F16.gguf"!pip -q install -U "huggingface_hub[cli]"!hf download {REPO} {F_MODEL} {F_MMPROJ} --local-dir {MODEL_DIR}!ls -lh {MODEL_DIR}
```

## **16. 前台启动大语言模型（不推荐）**

推荐使用后面的 Python 脚本在后台启动模型服务。

```
!~/.llama-app/llama serve \
  -m /tmp/models/Qwen3.8-27B-UD-Q4_K_XL.gguf \
  --mmproj /tmp/models/mmproj-F16.gguf \
  -ngl 99 \
  --split-mode layer \
  --tensor-split 1,1 \
  -c 4096 \
  --host 0.0.0.0 \
  --port 8080
```

## **17. 检查大语言模型健康状态**

```
!curl http://127.0.0.1:8080/health
```

## **18. 使用 Python 脚本后台启动大语言模型（推荐）**

```
import subprocessimport oslog = open("/tmp/llama.log", "w")process = subprocess.Popen([    os.path.expanduser("~/.llama-app/llama"),    "serve",    "-m", "/tmp/models/Qwen3.8-27B-UD-Q4_K_XL.gguf",    "--mmproj", "/tmp/models/mmproj-F16.gguf",    "-ngl", "99",    "--split-mode", "layer",    "--tensor-split", "1,1",    "-c", "4096",    "--host", "0.0.0.0",    "--port", "8080"], stdout=log, stderr=subprocess.STDOUT, start_new_session=True)print("服务进程 PID:", process.pid)
```

## **19. 检查模型是否启动成功**

```
!curl http://127.0.0.1:8080/health
```

## **20. 查询当前支持的模型列表**

```
!curl http://127.0.0.1:8080/v1/models
```

## **21. 大语言模型对话测试（流式输出）**

```
%%bash

curl -N http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen3.8-27B-UD-Q4_K_XL.gguf",
    "messages": [
      {
        "role": "user",
        "content": "AI 在 2050 年会发展成什么样？"
      }
    ],
    "max_tokens": 512,
    "temperature": 0.7,
    "stream": true
  }'
```

## **22. 大语言模型对话测试（开启深度思考）**

```
%%bash

curl -N http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen3.8-27B-UD-Q4_K_XL.gguf",
    "messages": [
      {
        "role": "user",
        "content": "解释摩尔定律。"
      }
    ],
    "chat_template_kwargs": {
      "enable_thinking": true
    },
    "reasoning_format": "deepseek",
    "max_tokens": 2048,
    "temperature": 0.6,
    "top_p": 0.95,
    "stream": true
  }'
```

## **23. 大语言模型对话测试（一次性返回完整内容）**

开启深度思考，关闭流式输出，一次性打印完整对话结果。

```
%%bash

curl -s http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen3.8-27B-UD-Q4_K_XL.gguf",
    "messages": [
      {
        "role": "user",
        "content": "大海为什么是蓝色"
      }
    ],
    "chat_template_kwargs": {
      "enable_thinking": true
    },
    "max_tokens": 2048,
    "temperature": 0.6,
    "stream": false
  }' | python -m json.tool --no-ensure-ascii
```

## **24. 大语言模型推理性能测试与统计**

统计模型生成的 Token 数量、请求总耗时及平均生成速度。

```
import timefrom openai import OpenAI# 初始化客户端client = OpenAI(    base_url="http://127.0.0.1:8080/v1",    api_key="local")# 自动获取模型名称model = client.models.list().data[0].idprint(f"当前模型：{model}")print("开始性能测试...\n")# 开始计时start = time.time()response = client.chat.completions.create(    model=model,    messages=[        {            "role": "user",            "content": "请写一篇500字的人工智能科普文章"        }    ],    max_tokens=1024,    extra_body={        "chat_template_kwargs": {            "enable_thinking": False        }    })# 统计性能elapsed = time.time() - starttokens = response.usage.completion_tokensprint(response.choices[0].message.content)print("\n========== 性能统计 ==========")print(f"生成Token数量：{tokens}")print(f"总耗时：{elapsed:.2f} 秒")print(f"平均生成速度：{tokens / elapsed:.2f} Token/s")print("==============================")
```



https://huggingface.co/Xylolabs/Qwen3.8-27B-GGUF


https://github.com/ggml-org/llama.cpp


