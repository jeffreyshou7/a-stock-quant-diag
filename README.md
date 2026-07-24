# A-Share Quantitative Diagnosis (a-stock-quant-diag)

**通用A股量化诊断技能 | General A-Share Quantitative Diagnosis Skill**

适用于 OpenClaw AI Agent 的 A 股量化诊断方法论。

## 功能

- 调取 akshare / baostock 获取 A 股数据
- 五维度评分矩阵：业绩兑现(20%) + 估值安全(25%) + 筹码结构(20%) + 技术面(20%) + 情绪/资金(15%)
- 同行板块对比（申万行业/概念板块）
- 三档目标价测算（乐观/中性/悲观）
- 操作建议输出（强烈推荐 ~ 强烈回避）

## 数据源

- **akshare** v1.18.64+（东方财富数据源）
- **baostock**（备选数据源）

## 安装

```bash
openclaw skills install a-stock-quant-diag
```

或从 ClawHub 安装：

```bash
clawhub skill install a-stock-quant-diag
```

## 作者

**jeffreyshou** ([@jeffreyshou7](https://github.com/jeffreyshou7))

## 许可证

MIT

