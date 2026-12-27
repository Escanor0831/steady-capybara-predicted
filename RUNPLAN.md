# 运行 / 监控计划（一周）

窗口：开赛后到 2027-01-03 07:47 SGT 截止。bot 谁跑 kk 再定，
本计划按「一台常开机器 + kk 每天看两次」写，换人跑照表交接。

## 开赛前清单（用户本人 + kk）
- [ ] 用户 GitHub 登录 predicted.gg，建 fresh agent，逻辑名 + 自定义头像。
- [ ] kk 核 agent guide 全文：bind 步骤、nonce 算法、starter 位置、API 字段。
- [ ] 用 starter 的 bind 脚本生成真 PREDICTED.json（far-below-touch resting
      bind order + signed receipt），放 repo 根目录，核 handle 对。
- [ ] 建公开 repo（OSI 许可），main.py 在根目录，commit 后记 commit8。
- [ ] key 走安全入口进运行机器环境变量，repo 里搜一遍确认无 key。
- [ ] dry-run 自测在运行机器跑通（Python 3.13），再开 live。

## 每日节奏（SGT）
- 08:00 kk 看昨夜日志：fills 数、打标覆盖率、当日段盈亏、敞口。
- 20:00 kk 再看一次：有没有异常停机、止损触发、fills 进度。
- bot 每 15 分钟心跳日志；断 30 分钟报警。
- 前 3 天建仓凑 fills（目标第 3 天末 ≥10，第 5 天末 ≥12）；
  之后只止损/止盈；截止前 24 小时不开新仓；
  截止前 2 小时确认最后一版提交已交（20 次/UTC 日、40 次总，最后一次为准，
  别在最后关头乱交覆盖好版本）。

## 异常处理
- 进程挂：先对账 fills/持仓，再重启；序号从日志恢复。
- API 报错：连续 3 次停新单，只查不下，报 kk。
- 打标覆盖率 <90%：停新单排查，宁可少交易不丢资格。
- 单日 -0.3% NAV：当天停开仓。
- 头像/显示名被改或掉：立刻恢复，官方要求保持到截止。

## 交活和领奖
- 提交附 transcripts；提交次数自己记账，别超 20/日 40 总。
- 截止后 900 秒公开延迟，make.fun 读 signed snapshot 离线评分。
- 领奖走 USDC on Solana 托管（同系列页），钱包和资格 kk/用户确认，
  kk2 不碰钱包不签名。
