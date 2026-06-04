---
name: pippit-smart-video-agent
description: >
  火山引擎智能视觉“小云雀-智能生视频Agent”PippitIV2VCVToB API。
  适用于用户给出提示词、参考图 URL、参考视频 URL，想生成 15s/30s/40-60s
  营销/宣传/智能生视频，或当 Seedance 2.0 方舟 ARK API 未开通但视觉 CV OpenAPI 可用时作为替代链路。
metadata:
  openclaw:
    emoji: "🎬"
    requires:
      env:
        - VOLC_ACCESSKEY
        - VOLC_SECRETKEY
    primaryEnv: VOLC_ACCESSKEY
---

# 小云雀 / Pippit 智能生视频 Agent API

## 触发场景

使用本 skill 当用户提到：
- “小云雀”
- “PippitIV2VCVToBSubmitTask”
- “智能生视频 Agent”
- “用这个火山 API 生成视频”
- Seedance 2.0 ARK API 因 `ModelNotOpen` 不可用，需要改走火山智能视觉 CV OpenAPI 生成视频

## API 基本信息

文档链接：`https://api.volcengine.com/api-docs/view?serviceCode=cv&version=2024-06-06&action=PippitIV2VCVToBSubmitTask`

提交任务：
- ServiceCode: `cv`
- Version: `2024-06-06`
- Action: `PippitIV2VCVToBSubmitTask`
- Endpoint: `https://visual.volcengineapi.com/` 或火山 OpenAPI SDK 自动 endpoint
- 鉴权：火山 OpenAPI AK/SK 签名，不是 ARK_API_KEY
- req_key 固定：`pippit_iv2v_cvtob`

查询任务：
- Action: `PippitIV2VCVToBGetResult`
- Version: `2024-06-06`
- 通常用提交返回的 `data.task_id` 查询
- `req_key`: 固定 `pippit_iv2v_cvtob`
- `req_json`: 可选，JSON 序列化字符串；当前文档示例用于隐性水印/AI 生成标识 `aigc_meta`
- 成功响应 `data.status` 示例为 `done`，`data.video_url` 为生成视频 URL，`data.resp_data` 可能是字符串 JSON（如 `{"Duration":"5.05"}`），需二次解析

## 提交任务参数

必填：
- `req_key`: 固定 `pippit_iv2v_cvtob`
- `prompt`: 视频提示词，中英文均可，≤ 2000 字

可选：
- `img_url_list`: 参考图 URL 数组，公网可访问
- `video_url_list`: 参考视频 URL 数组，公网可访问
- `ratio`: `16:9` / `9:16` / `4:3` / `3:4`，不填则 Agent 自动推荐
- `duration`: `～15s` / `～30s` / `40～60s`，不填则 Agent 自动推荐
- `language`: 默认 `Chinese`，也支持 English/Japanese/Thai/.../Arabic
- `accent`: 默认 `PuTongHua`，如 `DongBeiHua` / `HeNanHua` / `TaiWanQiang` / `SichuanHua`
- `enable_watermark`: 默认 `true`，是否开启明水印

素材限制：
- 图片 + 视频总数 ≤ 50
- 单图 ≤ 20MB，分辨率 ≤ 4096×4096
- 单视频 ≤ 3 分钟且 ≤ 200MB
- URL 必须公网可访问

## 请求示例

```json
{
  "req_key": "pippit_iv2v_cvtob",
  "prompt": "输入提示词",
  "img_url_list": ["https://xxxx/image.png"],
  "video_url_list": ["https://xxxx/video.mp4"],
  "ratio": "16:9",
  "duration": "～15s",
  "language": "Chinese",
  "accent": "PuTongHua",
  "enable_watermark": true
}
```

成功响应：

```json
{
  "code": 10000,
  "data": {"task_id": "7392616336519610409"},
  "message": "Success",
  "status": 10000
}
```

## 错误码重点

- `10000`: 请求成功
- `50400 ECAuth`: 权限校验失败，检查 AK/SK 或服务开通
- `50200 ECReqInvalidArgs`: 参数错误
- `50201 ECReqMissingArgs`: 缺少参数
- `50204 ECParseArgs`: 参数类型错误/参数缺失
- `50213 ECReqBodySizeLimited`: 请求 Body 超过 10MB
- `50412 Text Risk Not Pass`: 输入文本前审核未通过
- `50413 Post Text Risk Not Pass`: 输入文本 NER/IP/Blocklist 拦截
- `50411 Pre Img Risk Not Pass`: 输入图片前审核未通过
- `50511 Post Img Risk Not Pass`: 输出图片后审核未通过
- `50512 Post Text Risk Not Pass`: 输出文本后审核未通过
- `50430`: 并发超限，稍后重试
- `50210/50209/50211/50214`: 视频解码、空视频、尺寸、时长问题

## 与 Seedance 2.0 ARK API 的区别

- Seedance 2.0 方舟 API 使用 `ARK_API_KEY` + `/api/v3/contents/generations/tasks`。
- Pippit 小云雀使用火山智能视觉 CV OpenAPI，走 AK/SK 签名，凭据通常在 `<LOCAL_OPENCLAW_PATH>
- Pippit 更像“智能生视频 Agent”，可接受多图/多视频，并自动生成成片；不是直接调用 `doubao-seedance-2-0-260128` model id。

## 实操注意

1. 优先读取 `<LOCAL_OPENCLAW_PATH> AK/SK。
2. 参考图/视频必须先上传到公网 URL；本地路径不能直接传。
3. 提交后保存原始 request/response JSON 到任务目录。
4. 用查询接口轮询，成功后提取视频 URL 并下载到本地，再发给主人。
5. 遇到审核拦截，先简化/改写 prompt，不要重复原请求硬刷。
6. 若 Pippit 返回 `50400 Access Denied`，不要停在报错说明；按 `references/pippit-to-jimeng-fallback.md` 改走 Jimeng 3.0 Pro 备用链路，并明确告知用户当前 AK/SK 没有小云雀接口权限。

## 备用链路参考

- `references/pippit-to-jimeng-fallback.md`：Pippit 权限失败时，复用同一火山凭据改走 Jimeng 3.0 Pro、处理 `50430` 并发限流、下载验证后交付的流程。
