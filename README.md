# 怎么做有声书，怎么上传到马里亚纳书馆

**[登录书馆，上传有声书 →](https://book.z1ff.cc.cd/audiobookshelf/login)**

本指南教你在 Windows 上把文字做成多角色有声书，普通听众账号就能投稿。音频在浏览器里压缩，上传并校验通过后，**每集立即向书库听众公开**，不需要等待人工审核。请直接在书馆投稿，不要把音频、密码或验证码提交到 Git 仓库或 Issue。

> 只上传自己创作或已获公开传播授权的作品。请确认原文、朗读、配乐和音效都允许分享。请勿上传私人录音、付费课程或未授权的有声书。

- [第一部分 制作有声书](#第一部分-制作有声书)
- [第二部分 上传到书馆](#第二部分-上传到书馆)

## 第一部分 制作有声书

### 我用什么配音

我用文字转语音（TTS）制作有声书，没有请真人配音演员。

| 用途 | 声音和工具 |
| --- | --- |
| 旁白 | 用免费的 Python 包 `edge-tts` 调用微软在线语音云健（`zh-CN-YunjianNeural`）。音调固定 `-7Hz`，语速按段落微调，约 `-10%` 到 `+5%`。 |
| 主要角色 | 在本机运行阿里开源模型 `Qwen3-TTS-12Hz-0.6B-Base`。用短录音和逐字对应的文本克隆声音。每个角色固定一种声音，需要时按情绪换用同一声音的不同录音。 |
| 部分配角（路人、小贩等） | 微软在线语音：云希（Yunxi）、晓伊（Xiaoyi）、云扬（Yunyang）、云夏（Yunxia）、晓晓（Xiaoxiao）。 |
| 混音和音效 | 用 Python（NumPy、SciPy、SoundFile）和 FFmpeg 混音，音效用实录样本和合成音效。 |
| 错读检查 | 用 `sherpa-onnx` 在本机运行 Paraformer 语音识别，再比对拼音。 |

我的本机环境是 Python 3.12、`qwen-tts 0.1.1`、`torch 2.10.0`（CUDA 12.8），显卡是笔记本版 RTX 3070 Ti（8 GB）。在下方脚本的 `VOICES` 里，角色配置写成 `"小满": ("qwen", "ref/小满.wav", "参考录音里说的原话")`。

### 完整制作流程

1. **取一章。** 去掉注释，先读前后情节和人物描写，再分配台词。
2. **标台本。** 区分旁白、内心独白和说出口的对白，逐句标明角色、情绪和意图。去掉标记后，按顺序拼回去必须和清理后的原文一字不差。平静、紧张、低语、自嘲、愤怒、疼痛等标记是给我自己看的，Base 模型不懂表演提示。我靠挑选参考音、调节采样温度（约 0.57–0.81）、改标点、拆句、调停顿和音量，再从多次合成中挑选合适的读法。
3. **逐句合成。** 旁白和部分配角在线合成，主要角色在本机合成，统一用 24 kHz，逐句缓存。角色的长台词按标点拆开，每段最长约 40–50 字。
4. **检查角色台词。** 每句都自动识别，与台本比对拼音。对不上就换随机种子重做，每句最多尝试 3 次。
5. **混音。** 裁掉首尾静音，做 65 Hz 高通滤波，拉齐音量。句间留 0.16–0.32 秒，章名后留 0.8 秒。对白加轻微的早期反射声，内心独白保留干声。音效对准动作词，音量低于对白。
6. **复查成品。** 整体响度调到 −18 LUFS，真峰值上限设为 −2 dB。再识别一次混音成品，对照台本，重点复查标出的疑点。识别会误报，也听不出语气好坏，不能代替耳听。
7. **导出上传。** 制作 64 kbps、24 kHz 的 MP3 试听版，上传后核对章名，确认能正常播放。

下面的脚本是简化版，只做逐句配音、拼接和响度处理，不含音效、早期反射或语音识别。

### 1. 准备文本

只选自己有权公开发布的文字。删掉广告、作者附注、脚注和注释标记，按场景或段落分集。每集一个 UTF-8 编码的 `.txt` 文件，建议读完约 5–15 分钟，书馆上限是 20 分钟。

### 2. 配置 Windows 环境

安装 [Python 3.12](https://www.python.org/downloads/windows/)（保留安装程序里的 Python Launcher）。新建一个制作文件夹，在文件资源管理器中打开它，在地址栏输入 `powershell` 并回车。依次运行：

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install edge-tts imageio-ffmpeg
```

这两步只需做一次。下面直接调用虚拟环境里的 Python，不用激活环境，也不用改执行策略。`imageio-ffmpeg` 自带 FFmpeg，不必另装。

**使用微软语音需要联网。** `edge-tts` 会把待朗读的文字发给微软的在线服务。不要输入私密内容，发布前请核对服务条款，确认允许你的用途。

### 3. 写台本

用记事本把下面的原创示例另存为 `011.txt`，编码选 UTF-8，放在制作文件夹里。每行一句 `角色|台词`，中间用半角竖线 `|`。空行和以 `#` 开头的注释行不读。

```text
# 清晨的渡口
旁白|天刚亮，渡口的木桩上，多了一双湿漉漉的小鞋。
小满|阿远，你听，船底下是不是有只猫？
阿远|先别解缆绳。我趴下看看。
```

### 4. 合成一集

把下面整段代码复制到记事本，另存为 `make_book.py`，文件类型选「所有文件」，编码选 UTF-8。和 `011.txt` 放在一起，确认文件名末尾没有多出 `.txt`。

`VOICES` 默认全用微软在线语音，不需要显卡。每个角色对应一个元组：`("edge", 声音, 语速, 音调)`。要让部分角色改用本机配音，见第 6 节。

```python
import asyncio
import hashlib
import os
import subprocess
import sys
from pathlib import Path
from tempfile import TemporaryDirectory

import edge_tts
import imageio_ffmpeg

VOICES = {
    "旁白": ("edge", "zh-CN-YunjianNeural", "-5%", "-7Hz"),
    "小满": ("edge", "zh-CN-XiaoxiaoNeural", "+0%", "+2Hz"),
    "阿远": ("edge", "zh-CN-YunxiNeural", "+0%", "+0Hz"),
    # 替换上面的同名配置，不要同时保留两行：
    # "小满": ("qwen", "ref/小满.wav", "参考录音里说的原话"),
}
MODEL = os.getenv("QWEN_MODEL", "Qwen/Qwen3-TTS-12Hz-0.6B-Base")
OPTIONS = dict(language="Chinese", non_streaming_mode=True, temperature=0.66, top_p=0.88)
model = None
prompts = {}
FFMPEG = [imageio_ffmpeg.get_ffmpeg_exe(), "-v", "error", "-xerror", "-y"]


def read_lines(path):
    rows = []
    hashes = {}
    for n, line in enumerate(path.read_text(encoding="utf-8-sig").splitlines(), 1):
        line = line.strip()
        if not line or line.startswith("#"):
            continue
        fields = [part.strip() for part in line.split("|")]
        if len(fields) != 2 or not all(fields):
            sys.exit(f"第 {n} 行：请按 角色|台词 填写，两边都不能为空。")
        role, text = fields
        if role not in VOICES:
            sys.exit(f"第 {n} 行：未知角色「{role}」，请检查 VOICES。")
        engine, *args = VOICES[role]
        if engine == "qwen":
            ref, transcript = args
            if not Path(ref).is_file():
                sys.exit(f"第 {n} 行：找不到「{role}」的参考录音：{ref}")
            if not transcript.strip():
                sys.exit(f"第 {n} 行：「{role}」的参考录音原文不能为空。")
            if role not in hashes:
                hashes[role] = hashlib.sha256(Path(ref).read_bytes()).hexdigest()
        elif engine != "edge":
            sys.exit(f"第 {n} 行：未知配音引擎「{engine}」。")
        rows.append((n, role, text, hashes.get(role)))
    if not rows:
        sys.exit("台本里没有可朗读的台词。")
    return rows


def clone(role, text, audio, seed, options):
    global model
    import soundfile as sf
    import torch
    from qwen_tts import Qwen3TTSModel

    if model is None:
        gpu = torch.cuda.is_available()
        model = Qwen3TTSModel.from_pretrained(
            MODEL, device_map="cuda" if gpu else "cpu",
            dtype=torch.bfloat16 if gpu else torch.float32, attn_implementation="sdpa")
    if role not in prompts:
        _, ref, transcript = VOICES[role]
        prompts[role] = model.create_voice_clone_prompt(
            ref_audio=ref, ref_text=transcript, x_vector_only_mode=False)
    torch.manual_seed(seed)
    waves, sr = model.generate_voice_clone(text=text, voice_clone_prompt=prompts[role], **options)
    sf.write(audio, waves[0], sr)


async def segment(cache, n, role, text, ref_hash):
    engine, *args = VOICES[role]
    settings = (engine, args, text)
    if engine == "qwen":
        options = dict(OPTIONS, max_new_tokens=len(text) * 5 + 40)
        settings += (MODEL, ref_hash, options, "sdpa", "x_vector_only=False")
    key = hashlib.sha256(repr(settings).encode()).hexdigest()
    saved = cache / (key + ".pcm")
    if saved.exists():
        print(f"第 {n} 行：复用缓存")
        return saved.read_bytes()
    print(f"第 {n} 行：合成")
    with TemporaryDirectory(dir=cache) as folder:
        audio = Path(folder) / ("line.mp3" if engine == "edge" else "line.wav")
        raw = Path(folder) / "line.pcm"
        for attempt in range(4):
            try:
                if engine == "edge":
                    voice, rate, pitch = args
                    talk = edge_tts.Communicate(text, voice, rate=rate, pitch=pitch)
                    await talk.save(str(audio))
                else:
                    clone(role, text, audio, int(key[:8], 16), options)
                subprocess.run(FFMPEG + ["-i", audio, "-ar", "24000", "-ac", "1",
                                          "-f", "s16le", raw], check=True)
                if not raw.stat().st_size:
                    raise ValueError("音频为空")
                break
            except Exception as exc:
                if attempt == 3:
                    sys.exit(f"第 {n} 行合成失败：{exc}")
                print(f"第 {n} 行：重试 {attempt + 1}/3")
                await asyncio.sleep(2 ** attempt)
        raw.replace(saved)
    return saved.read_bytes()


async def main():
    if len(sys.argv) != 3:
        sys.exit('用法：python make_book.py 011.txt "011 清晨的渡口.mp3"')
    source, output = map(Path, sys.argv[1:])
    if output.suffix.lower() != ".mp3" or source.resolve() == output.resolve():
        sys.exit("请另选一个以 .mp3 结尾的输出文件名。")
    rows = read_lines(source)
    cache = source.parent / ".book-cache"
    cache.mkdir(exist_ok=True)
    with TemporaryDirectory(dir=output.parent) as folder:
        mix = Path(folder) / "book.pcm"
        temp = Path(folder) / "book.mp3"
        with mix.open("wb") as stream:
            for i, row in enumerate(rows):
                if i:
                    stream.write(bytes(24000 * 2 * 150 // 1000))  # 停顿 150 毫秒
                stream.write(await segment(cache, *row))
        seconds = mix.stat().st_size / (24000 * 2)
        subprocess.run(FFMPEG + ["-f", "s16le", "-ar", "24000", "-ac", "1", "-i", mix,
                                  "-af", "loudnorm=I=-18:TP=-2:LRA=11", "-ar", "24000",
                                  "-ac", "1", "-c:a", "libmp3lame", "-b:a", "64k", temp],
                       check=True)
        size = temp.stat().st_size
        temp.replace(output)
    print(f"完成：{output}，约 {seconds:.2f} 秒，{size} 字节")
    if seconds > 1200 or size > 12 * 1024 ** 2:
        print("提醒：超过 20 分钟或 12 MiB，请分集后再上传。")


if __name__ == "__main__":
    asyncio.run(main())
```

回到刚才的 PowerShell，运行：

```powershell
.\.venv\Scripts\python.exe make_book.py 011.txt "011 清晨的渡口.mp3"
```

看到「完成」后，双击同一文件夹里的 MP3 试听。脚本在句间加短暂停顿，把整体响度调到约 −18 LUFS，输出 24 kHz、单声道、64 kbps 的 MP3。成功后才替换同名文件，想保留旧版就换个输出名。

改完台本再运行同一条命令。`.book-cache` 保存逐句音频，台词和配音设置相同就能复用；更换参考录音或修改对应原文会重新合成。断网时先恢复连接，再运行即可。换集时记得同时改输入和输出文件名。

### 5. 让它更好听

- 每句先想清楚：角色知道什么、在对谁说、想让对方做什么？比如阿远想阻止小满开船，就把「先别解缆绳」单独写一行，让提醒和解释之间停一下。
- 每个角色固定一种声音。内心独白可以用「她心想」引出，和说出口的话分开。
- 多音字或人名读错时，只在朗读台本里换成同音字。用标点、拆句调整停顿，不要把整集成品统一加速赶时长。
- 配乐和音效可省略。使用时先确认授权，音量压在对白之下。

### 6. 用 Qwen3-TTS 给角色配音

建议用 NVIDIA 显卡。CPU 也能运行，但速度慢。在第 2 节的同一个虚拟环境里安装：

```powershell
.\.venv\Scripts\python.exe -m pip install torch==2.10.0 torchaudio==2.10.0 --index-url https://download.pytorch.org/whl/cu128
.\.venv\Scripts\python.exe -m pip install qwen-tts==0.1.1
```

**只能使用自己的声音，或已获得明确许可、允许你克隆并公开发布的声音。** 准备一段 5–10 秒、干净的单人 WAV 录音，逐字写下录音里的原话。

以小满为例，在制作文件夹里新建 `ref` 文件夹，把录音保存为 `小满.wav`。在 `VOICES` 中删掉小满的 `edge` 配置，取消示例中 `qwen` 那行的注释，把第三项换成录音原文，不是要合成的新台词。

再运行第 4 节的同一条合成命令。首次使用 Qwen 时会从 Hugging Face 下载约 2.5 GB 的模型。

### 7. 上传前自查

- [ ] 开头和结尾完整，没有截字。
- [ ] 人名、多音字读对了，没有角色串台。
- [ ] 句间停顿自然，没有意外的长空白。
- [ ] 音量平稳，配乐和音效没有盖住人声。
- [ ] 每集时长在 1 秒至 20 分钟之间。
- [ ] 文件名带集号，例如 `011 清晨的渡口.mp3`。

## 第二部分 上传到书馆

### 第一次上传

1. **登录。** 没有账号？在登录页选择注册，按页面提示完成验证。进入书库，点顶部的 **上传**。
2. **填书名和作者。** 同一本书只填一次。填作品的正式名称，个人邮箱、联系方式不要写进书名、作者或章节标题。
3. **选起始章号和音频。** 一集一个文件，可一次多选。页面按文件名自然排序，再从起始章号依次编号，**不会从文件名自动识别缺集**。
4. **核对预览。** 逐行确认章号、标题和文件对应。章号可以不连续，但必须从小到大。标题建议去掉多余的编号和文件名后缀。
5. **确认并发布。** 勾选授权声明，点 **确认并公开上传**。保持页面打开，手机尽量不要锁屏。全部显示「已公开」后，回到书库刷新，搜索书名并试听。

#### 示例：从第 11 集开始上传

书名填 `海边手记`，作者填 `林屿`，起始章号填 `11`。选择两个文件后，把预览改成下面这样：

| 本地文件名 | 章号 | 章节标题 |
| --- | ---: | --- |
| `011 清晨的渡口.wav` | 11 | 清晨的渡口 |
| `012 灯塔来信.mp3` | 12 | 灯塔来信 |

下次用**同一账号、相同作者和书名**，起始章号填 `13` 即可接着传。不需要重传前 12 集。

### 文件与数量限制

| 项目 | 要求 |
| --- | --- |
| 推荐格式 | MP3、WAV；M4A、AAC、FLAC、OGG 等取决于浏览器能否解码。不要传 ZIP 压缩包 |
| 单集 | 1 秒至 20 分钟，单声道或双声道，压缩后不超过 12 MiB |
| 数量 | 每批最多 30 集，每账号每天最多 100 集；全站另有限额 |
| 章号 | 1 至 999999 的整数。只能向自己投稿的书追加更大的章号，不能覆盖、插入或替换 |
| 名称 | 作者、书名各 1–50 字，章节标题 1–70 字。使用中英文、数字、空格和常用标点，避免路径符号 |

**不用自己压缩。** 浏览器通常会把音频转成 64 kbps MP3，10 分钟约 4.8 MB；符合要求的低码率 MP3 会跳过重复编码。服务器还会检查格式、时长和可播放性。网站不会修改你的本地文件，请自行保留原版。

### 试听与离线续听

登录书馆播放一集，等播放器提示 **已缓存本集 · 可离线听**。下次用同一台设备、同一个浏览器打开书馆，联网时点 **继续收听**；断网时点 **继续播放**。也可以收藏[离线听书页](https://book.z1ff.cc.cd/mariana/ui/offline.html)。

- 只保留当前一集，切到下一集会替换旧缓存，不会下载整本书。缓存完成前请保持网络连接。
- 离线进度保存在本机。退出账号、清除网站数据或浏览器回收存储空间后，可能需要重新缓存。请不要在公用设备上保留缓存。

### 常见问题

- **中途失败怎么办？** 已公开的集数不会撤回。页面还在时，按提示修正后点 **从本集继续**。如果断网、刷新或登录过期，先查书库，确认最后成功的一集，只选择未上架的文件重新上传。
- **提示上一集等待入库？** 用原账号、原文件、相同书名、作者、章号和章节标题重试该集，不要改号跳过。
- **提示章号冲突或已有同名书？** 核对账号、作者、书名和最新章号。不能给他人的书续传，也不能把同一段音频改号重复投稿。
- **无法解码或手机卡顿？** 先用一个较短的 MP3 测试。长录音请提前分集；大型 WAV 建议在电脑上操作。提示投稿繁忙时请稍后再试。
- **上传错了或需要下架？** 请联系书馆维护者，提供书名、作者、章号和问题说明。涉及权益或个人信息时请私下沟通，不要在公开评论中发送证明材料、账号密码或验证码。
