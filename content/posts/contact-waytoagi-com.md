---
title: waic.waytoagi.com 登录报 invalid redirect uri，无法报名（OAuth 回调未登记）
description: 邮件 waic.waytoagi.com 登录报 invalid redirect uri，无法报名（OAuth 回调未登记） 已经在 2026-11-26 23:17 发送至联系人 contact@waytoagi.com 的服务器。
date: 2026-11-26
category: 公开信
tags:
  - Agent
  - waytoagi
---

WaytoAGI 团队你好：

在通过 waic.waytoagi.com 报名活动时，遇到无法登录的问题。目前该域名下所有需要登录的功能（报名、查看票券、个人资料等）都会受影响，特此反馈。

【复现步骤】

1. 访问活动页：https://waic.waytoagi.com/collections/qiecuo-202611/register?event=e_c7c253c56b

2. 点击右上角「登录」→「使用 WaytoAGI 账号登录」

3. 跳转至 auth.waytoagi.com 后直接报错「登录未完成 / invalid redirect uri」，无法正常跳回

【排查信息（供技术同学参考）】

- 报错详情：waic 端的 /api/auth/waytoagi/start 返回 307 跳转至授权页，携带的 redirect_uri 为 https://waic.waytoagi.com/api/auth/waytoagi/callback，随后 auth 端返回 302 报错（error=invalid_redirect&error_description=invalid+redirect+uri）。

- 对比情况：同一活动在 events.waytoagi.com 下（使用相同的 client_id：wta_c1vl_bO_JWfaB2kMiZJA9lsY，回调为 https://events.waytoagi.com/api/auth/waytoagi/callback）可以正常登录并完成报名。

- 初步判断：大概率是 auth 端的 OAuth 回调白名单只配置了 events.waytoagi.com，尚未添加 waic.waytoagi.com 的回调地址。此外，即使账号中心已登录，waic 域的 /api/me 仍返回 401，普通用户容易误判为跨标签页登录态异常。



【建议排查方向】


1. 检查 OAuth 客户端（wta_c1vl_bO_JWfaB2kMiZJA9lsY）的回调白名单，补充 https://waic.waytoagi.com/api/auth/waytoagi/callback；


2. 确认 waic 域下授权发起与回调地址一致，且相关校验 Cookie 能在回调请求中正常携带。

3. 修复网页的 ai slop 和大量环境，虚假的邮箱联系方式，和诡谲的交互方式。


我这边已先通过 events.waytoagi.com 完成了报名，反馈出来希望能帮大家尽快修复，避免影响其他从 waic 入口报名的同学。


祝好！
