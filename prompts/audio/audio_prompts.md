# 音频生成提示词模板

---

## 模板一：BGM（背景音乐）

### 提示词模板
```
Genre: {{genre}} (casual mobile game)
Mood: {{mood}}
Tempo: {{tempo}} BPM
Instruments: {{instruments}}
Duration: {{duration}} seconds
Loop: yes (seamless)
Reference: {{reference_game_or_song}}

Description: {{detailed_description}}
```

### 找不同游戏 BGM 示例

```
## 通用 BGM
Genre: light pop / casual game
Mood: cheerful, relaxed, curious
Tempo: 100 BPM
Instruments: xylophone, ukulele, light percussion, soft pads
Duration: 45 seconds
Loop: yes
Reference: similar to "Animal Crossing" daytime theme

Description: 轻松愉快的背景音乐，让人感觉在悠闲地探索。
主旋律用木琴，节奏由尤克里里和轻打击乐支撑。
不要过于激烈，适合思考型游戏。中段有一个小高潮，然后回归主旋律。

## 限时紧张 BGM（最后15秒切换）
Genre: tension / casual game
Mood: urgent but fun, ticking clock
Tempo: 130 BPM
Instruments: pizzicato strings, clock ticking, light drums, marimba
Duration: 20 seconds
Loop: no
Description: 时间快到时播放，有紧迫感但不会焦虑。
像秒针滴答一样的节奏，配上越来越快的弦乐拨弦。
最后3秒有一个渐强到结束。
```

---

## 模板二：SFX（音效）

### 提示词模板
```
Sound effect for: {{scene_description}}
Category: {{category}} (UI / gameplay / feedback)
Duration: {{duration}} seconds
Emotion: {{emotion}}
Reference: {{reference_sound}}

Technical: 
- Format: mp3
- Bitrate: 192kbps
- Sample rate: 44100Hz
- Channels: mono
- Normalize to -3dB
```

### 找不同游戏 SFX 列表

| ID | 音效名 | 场景 | 提示词 |
|----|--------|------|--------|
| sfx_001 | sfx_diff_found | 找到不同点 | "Cheerful ding sound, like a small bell chime, with a sparkle effect, 0.5s, achievement feeling, positive feedback" |
| sfx_002 | sfx_wrong_click | 错误点击 | "Soft buzzer sound, gentle negative feedback, not harsh, 0.3s, like a muted 'boop'" |
| sfx_003 | sfx_level_complete | 关卡完成 | "Celebration jingle, 5-note ascending melody, xylophone + triangle, 1.5s, victory fanfare lite" |
| sfx_004 | sfx_level_fail | 关卡失败 | "Gentle descending tone, not too sad, soft strings, 1s, encourages retry" |
| sfx_005 | sfx_hint_use | 使用提示 | "Magical whoosh + chime, like casting a spell, 0.6s, curiosity" |
| sfx_006 | sfx_hint_highlight | 提示高亮闪烁 | "Soft pulsing tone, sine wave, 0.3s loop×3, guiding" |
| sfx_007 | sfx_star_earned | 获得星星 | "Bright twinkle, three ascending notes, 0.8s, reward" |
| sfx_008 | sfx_btn_click | 按钮点击 | "Crisp tap/click, UI feedback, 0.1s, clean and snappy" |
| sfx_009 | sfx_countdown | 倒计时最后5秒 | "Tick tock, each beat slightly higher pitch, metronome-like, 0.2s per tick" |
| sfx_010 | sfx_ad_prompt | 广告弹窗出现 | "Soft chime, inviting, 0.5s, non-intrusive" |

---

## 模板三：AI 音效生成工作流

```
### 推荐工具
- Suno AI（BGM）
- ElevenLabs（SFX）
- SFXR / jsfxr（像素风/8-bit音效）
- Freesound.org + AI筛选（免费素材）

### 流程
1. 策划在 Asset Spec 中填写音效需求表
2. AI 根据提示词模板生成音效
3. 人工试听筛选（通常生成3-5个候选）
4. 选定后规范化处理：
   - 格式转换（mp3）
   - 音量标准化（-3dB）
   - 裁切首尾静音
   - 命名并放入指定目录
5. 更新音频配置表
```
