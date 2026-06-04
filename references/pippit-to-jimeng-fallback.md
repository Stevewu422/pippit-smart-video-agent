# Pippit 小云雀失败时的 Jimeng 备用链路

适用：用户要求用小云雀 / `PippitIV2VCVToBSubmitTask` 生成视频，但当前 AK/SK 对 CV Pippit 接口返回权限类错误，且任务仍需要尽快出片。

## 已验证信号

- Pippit 提交返回 `50400 Access Denied` / `ECAuth`：优先判断为当前火山账号未开通该 Pippit 能力或 AK/SK 权限不覆盖该 Action；不要把它包装成“生成失败后继续等”。
- 若同一 `<LOCAL_OPENCLAW_PATH> 可用于 Jimeng 3.0 Pro，则可把同一分镜/参考图任务改走 `volc-jimeng-video-v30-pro`。
- Jimeng 备用链路可能返回 `50430 Request Has Reached API Concurrent Limit`，这属于并发限流，适合严格串行 + 定时重试，不要并发轰炸。

## 推荐处理顺序

1. 保存 Pippit request/response JSON 到任务目录，明确记录 `Action`、`code`、`message`，不泄露 AK/SK。
2. 若 `50400 Access Denied`，向用户简短说明“当前 AK/SK 没有小云雀接口权限”，同时启动 Jimeng 备用链路，而不是停在说明文档。
3. 备用链路必须遵守 Jimeng skill：一次只提交一个任务；命中 `50430` 时使用 60s 左右间隔重试。
4. 重试脚本应把每次返回写入日志；拿到 `task_id` 后进入轮询；拿到 `video_url` 后下载 MP4。
5. 交付前用 `ffprobe` 或 PyAV 验证文件存在、大小、时长、分辨率、音视频轨道，再用 Telegram 原生 `MEDIA:/absolute/path.mp4` 发送。

## 用户沟通口径

简短结论优先：

```text
主人，小云雀接口返回 50400 Access Denied，当前火山 AK/SK 没有这个接口权限。我已改走 Jimeng 3.0 Pro 备用链路；如果遇到 50430 并发限流，会按 60 秒串行重试，成功后下载并验 MP4 再发你。
```

## 不要做

- 不要在聊天里回显 AK/SK。
- 不要把 `50400 Access Denied` 说成“还在排队”。
- 不要在 `50430` 时并发启动多个 Jimeng 任务；会加重限流。
- 不要只返回视频 URL；先下载到本地并验证，再交付。