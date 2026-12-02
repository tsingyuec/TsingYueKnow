# 从 Cookie 到 OAuth2：Web 认证与授权体系

编号：S01 · 类型：系列课程 · 规模：4 讲 / 20 小节（约 28 小时）。

**内容**：从「服务器怎么记住你是谁」这个最朴素的问题出发，依次拆解 Cookie／Session／Token 的会话机制、JWT 的自包含令牌结构、SSO 的跨系统会话共享，最后落到 OAuth2 的授权委托与令牌颁发。四讲之间是递进关系：前一讲留下的问题，正好是后一讲的出发点——Cookie 有状态但难扩展，于是有了 Token；Token 无法自证，于是有了 JWT；单系统登录不够用，于是有了 SSO；SSO 里「凭什么把身份给第三方」说不清，于是有了 OAuth2。

**选材说明**：每一小节对应一支视频、一篇独立博客，不把多支视频合并成一篇。第1讲以「技术蛋老师」和「全栈码叔」的概念梳理为主干，另三支补不同讲法；第2讲从 JWT 结构讲到 SpringBoot 落地；第3讲覆盖原理、设计、对比与 Go 实现；第4讲以协议理解为主，黑马的长课作为工程实现参考。多 P 视频按 B 站分 P 处理，P 数与总时长在条目后标注。

## 课程目录

### 第1讲 会话与令牌：Cookie、Session、Token

- 1.1 Cookie、Session、Token 究竟区别在哪：如何保持用户登录状态（技术蛋老师） — [BV1ob4y1Y7Ep](https://www.bilibili.com/video/BV1ob4y1Y7Ep/)（13:42）
- 1.2 10 分钟弄懂 Cookie、Session、Token 的区别与用途（AI大模型全栈） — [BV1at421G7YC](https://www.bilibili.com/video/BV1at421G7YC/)（8:19）
- 1.3 Cookie、Session、Token 发展史与请求响应鉴权（全栈码叔） — [BV1b14y1J7Yv](https://www.bilibili.com/video/BV1b14y1J7Yv/)（23:55）
- 1.4 一节课彻底搞懂 Session 和 Cookie（特斯汀学院） — [BV1qu411Z745](https://www.bilibili.com/video/BV1qu411Z745/)（3 P，合计 1:18:10）
- 1.5 从一家奶茶店讲透登录：Cookie、Session、JWT（摆烂的小松薯） — [BV1rQHV6hEz1](https://www.bilibili.com/video/BV1rQHV6hEz1/)（2 P，合计 31:01）

### 第2讲 JWT：自包含令牌的结构与落地

- 2.1 JWT 认证原理、流程与 SpringBoot 实战（编程不良人） — [BV1i54y1m7cP](https://www.bilibili.com/video/BV1i54y1m7cP/)（6 P，合计 2:01:38）
- 2.2 15 分钟学会 JWT 的使用（Java大联盟） — [BV1cK4y197EM](https://www.bilibili.com/video/BV1cK4y197EM/)（16:21）
- 2.3 JWT 身份认证算法、落地方案及优缺点（张朝阳讲编程） — [BV13t5PzDEzh](https://www.bilibili.com/video/BV13t5PzDEzh/)（8:18）
- 2.4 API 身份验证：JWT 和 OAuth2 的分工（程序猿DD） — [BV1VTDAYYE5e](https://www.bilibili.com/video/BV1VTDAYYE5e/)（6:13）
- 2.5 SpringSecurity + JWT 项目级前后端分离认证授权（三更草堂） — [BV1mm4y1X7Hc](https://www.bilibili.com/video/BV1mm4y1X7Hc/)（41 P，合计 6:01:51）

### 第3讲 SSO：单点登录的会话共享

- 3.1 SSO 单点登录：多系统、单一位置登录的完整实现（尚学堂堂主） — [BV1ht4y1E7EL](https://www.bilibili.com/video/BV1ht4y1E7EL/)（21 P，合计 5:33:56）
- 3.2 SSO 与 OAuth2 有什么不同（IT老齐） — [BV14D4y1w7dN](https://www.bilibili.com/video/BV14D4y1w7dN/)（12:39）
- 3.3 SSO 单点登录原理（程序徐七） — [BV12a411273W](https://www.bilibili.com/video/BV12a411273W/)（4:34）
- 3.4 大白话手把手设计一个 SSO 单点登录系统（百里说Java） — [BV1kwUQYVEA5](https://www.bilibili.com/video/BV1kwUQYVEA5/)（16:38）
- 3.5 构建 OAuth2.0 和 SSO 单点登录服务（基于 go-oauth2）（老J在B站） — [BV1UA411v73P](https://www.bilibili.com/video/BV1UA411v73P/)（1:08:51）

### 第4讲 OAuth2：授权委托与令牌颁发

- 4.1 Spring Security OAuth2.0 认证授权快速入门（黑马程序员） — [BV1VE411h7aL](https://www.bilibili.com/video/BV1VE411h7aL/)（49 P，合计 8:19:38）
- 4.2 彻底理解 OAuth2 协议（太惨了这个人没昵称） — [BV1zt41127hX](https://www.bilibili.com/video/BV1zt41127hX/)（16:57）
- 4.3 OAuth 2.0 核心流程、攻击原理和保护机制（技术蛋老师） — [BV195Yfz9Ebw](https://www.bilibili.com/video/BV195Yfz9Ebw/)（14:06）
- 4.4 基本认证、Token、OAuth2、API Key 四种认证对比（IT老齐） — [BV1xz421879X](https://www.bilibili.com/video/BV1xz421879X/)（13:10）
- 4.5 20 分钟快速上手 OAuth2.0 入门（楼兰教你学AI） — [BV1SdBiYREgx](https://www.bilibili.com/video/BV1SdBiYREgx/)（28:06）

## 视频链接

- 第1讲：https://www.bilibili.com/video/BV1ob4y1Y7Ep/ ｜ https://www.bilibili.com/video/BV1at421G7YC/ ｜ https://www.bilibili.com/video/BV1b14y1J7Yv/ ｜ https://www.bilibili.com/video/BV1qu411Z745/ ｜ https://www.bilibili.com/video/BV1rQHV6hEz1/
- 第2讲：https://www.bilibili.com/video/BV1i54y1m7cP/ ｜ https://www.bilibili.com/video/BV1cK4y197EM/ ｜ https://www.bilibili.com/video/BV13t5PzDEzh/ ｜ https://www.bilibili.com/video/BV1VTDAYYE5e/ ｜ https://www.bilibili.com/video/BV1mm4y1X7Hc/
- 第3讲：https://www.bilibili.com/video/BV1ht4y1E7EL/ ｜ https://www.bilibili.com/video/BV14D4y1w7dN/ ｜ https://www.bilibili.com/video/BV12a411273W/ ｜ https://www.bilibili.com/video/BV1kwUQYVEA5/ ｜ https://www.bilibili.com/video/BV1UA411v73P/
- 第4讲：https://www.bilibili.com/video/BV1VE411h7aL/ ｜ https://www.bilibili.com/video/BV1zt41127hX/ ｜ https://www.bilibili.com/video/BV195Yfz9Ebw/ ｜ https://www.bilibili.com/video/BV1xz421879X/ ｜ https://www.bilibili.com/video/BV1SdBiYREgx/