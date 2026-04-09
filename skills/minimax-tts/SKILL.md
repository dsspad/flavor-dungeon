---
name: minimax-tts
description: MiniMax TTS 语音生成 - 使用 MiniMax API 生成高质量语音。支持多种音色、情感和语速控制。
triggers:
  - 生成语音
  - 朗读
  - TTS
  - 语音合成
---

# MiniMax TTS Skill

## 功能

使用 MiniMax TTS API 生成高质量语音。

## API 配置

- **Base URL**: https://api.minimax.chat/v1
- **TTS Endpoint**: /t2a_pro
- **API Key**: 从环境变量 MINIMAX_API_KEY 读取

## 使用方法

### 命令行

```bash
# 基础用法
curl -X POST https://api.minimax.chat/v1/t2a_pro \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $MINIMAX_API_KEY" \
  -d '{
    "model": "speech-01-turbo",
    "text": "你好，我是虾团的百变虾",
    "voice_id": "male-qn-qingse",
    "speed": 1.0
  }' \
  --output output.mp3
```

### 可用音色

| voice_id | 描述 |
|:---|:---|
| male-qn-qingse | 男声-清澈 |
| female-shaonv | 女声-少女 |
| female-chengshu | 女声-成熟 |
| male-jiaqiang | 男声-加强版 |
| female-yujie | 女声-御姐 |

### 参数说明

- **model**: `speech-01-turbo` (推荐)
- **text**: 要转换的文本（最多 5000 字）
- **voice_id**: 音色 ID
- **speed**: 语速（0.5-2.0，默认 1.0）
- **vol**: 音量（0.1-10.0，默认 1.0）
- **pitch**: 音调（-12 到 12，默认 0）

## 示例

### 生成温柔女声
```bash
curl -X POST https://api.minimax.chat/v1/t2a_pro \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $MINIMAX_API_KEY" \
  -d '{
    "model": "speech-01-turbo",
    "text": "欢迎收听山说节目，我是你的向导若子",
    "voice_id": "female-yujie",
    "speed": 0.9,
    "vol": 1.2
  }' \
  --output welcome.mp3
```

### 生成沉稳男声
```bash
curl -X POST https://api.minimax.chat/v1/t2a_pro \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $MINIMAX_API_KEY" \
  -d '{
    "model": "speech-01-turbo",
    "text": "今天我们来分析这个商业案例",
    "voice_id": "male-qn-qingse",
    "speed": 1.0
  }' \
  --output analysis.mp3
```

## 虾团集成

### 使用方式

```
@虾 生成语音 "欢迎收听山说节目"
@虾 用温柔女声朗读这段文案
@虾 生成冥想引导语音
```

## 注意事项

1. 文本长度限制：单次最多 5000 字符
2. 支持中文、英文、日文、韩文
3. 生成时间：约 1-3 秒/100 字
4. 输出格式：MP3

## 参考

- MiniMax 官网: https://www.minimaxi.com/
- TTS 文档: https://www.minimaxi.com/document/T2A%20pro
