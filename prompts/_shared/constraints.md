# 技术/平台约束（所有AI调用注入）

## 引擎约束
- Cocos Creator 3.8.x
- 渲染：2D 为主，Canvas 渲染优先（性能考虑）
- 物理：如有需要使用内置 2D 物理
- Tween：使用 cc.tween，禁止第三方 tween 库
- 存储：cc.sys.localStorage，单 key 不超过 1MB

## 平台约束
- 微信小游戏：
  - 不支持 eval / new Function / WebWorker（部分）
  - 不支持 DOM 操作
  - 首包 ≤ 4MB，分包单包 ≤ 20MB
  - wx.onTouchStart/Move/End 代替 DOM 事件
  - 广告：激励视频/插屏/Banner 三种
- 抖音小游戏：
  - 兼容大部分微信API，tt.xxx 替代 wx.xxx
  - 录屏分享能力（重点利用）
  - 关注/粉丝体系（社交裂变）

## 性能基线
- Draw Call：< 100（中端机）
- 内存：< 300MB
- 帧率：≥ 55fps（中端机常态）
- 首屏加载：< 3s
- 关卡切换：< 1s

## 必须遵守
1. 所有平台差异通过适配层处理，不直接调用 wx/tt API
2. 资源加载必须有 loading 状态
3. 网络请求必须有超时和重试
4. 音频播放必须先获得用户交互（微信要求）
5. 异常必须有全局兜底，不能白屏
