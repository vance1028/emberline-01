# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

高风险维修工单在创建后恰好 20 分钟到达现场 SLA 截止时刻时，调度扫描仍未将其标记为违约，必须等到时钟继续推进后才会升级。请修复这个截止边界，使工单在截止时刻到达时立即标记违约，同时保持截止前和已处理工单的现有行为。

## 含 Bug 版本

- 仓库：vance1028/emberline-01
- 仓库地址：https://github.com/vance1028/emberline-01.git
- parent SHA：b12bb7f0ec588c20b4c9a34e35e32f54e5bcb0d7

## 复现步骤

```bash
git clone -- https://github.com/vance1028/emberline-01.git bug-repro
cd bug-repro
git checkout --detach b12bb7f0ec588c20b4c9a34e35e32f54e5bcb0d7
go test ./internal/scheduler -run TestSchedulerSLABreach_AtExactDeadline -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/scheduler -run TestSchedulerSLABreach_AtExactDeadline -count=1 -v
=== RUN   TestSchedulerSLABreach_AtExactDeadline
    scheduler_test.go:90: expected SLA breach at the exact deadline
--- FAIL: TestSchedulerSLABreach_AtExactDeadline (0.00s)
FAIL
FAIL	github.com/ejina/ess-ops/internal/scheduler	0.002s
FAIL

```

stderr：

```text
warning: internal/scheduler/scheduler_test.go has type 100755, expected 100644
warning: internal/scheduler/scheduler_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/scheduler -run TestSchedulerSLABreach_AtExactDeadline -count=1 -v
=== RUN   TestSchedulerSLABreach_AtExactDeadline
    scheduler_test.go:90: expected SLA breach at the exact deadline
--- FAIL: TestSchedulerSLABreach_AtExactDeadline (0.01s)
FAIL
FAIL	github.com/ejina/ess-ops/internal/scheduler	0.112s
FAIL

```

stderr：

```text
warning: internal/scheduler/scheduler_test.go has type 100755, expected 100644
warning: internal/scheduler/scheduler_test.go has type 100755, expected 100644

```

## 通过条件

定向测试证明截止前不违约、恰好到达 20 分钟截止时立即违约；internal/scheduler、全量测试、构建和 vet 全部通过。
