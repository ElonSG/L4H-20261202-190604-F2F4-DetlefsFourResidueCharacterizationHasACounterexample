# Lean4Human publication

**Status: preparing**

The portal froze the input below with [Target.lean](Target.lean). Use these files to prepare the target and review it against the original source. Admission requires the source details, proposal, independent audit, owner merge and pinned elaboration described in the [Mathesis worksheet](../../PROPOSITION.md).

## Title

    【集成试点】Detlefs 四余数刻画存在反例（完整流程复验）

## Original statement

    是否存在正整数 n，使下列等价关系不成立？n 的每个素因子都至少为 13，当且仅当 n 的 24 次方模 2310 的余数属于 {1, 421, 631, 841}。提交的 Lean 证明应证成整个全称命题的否定。

## Source or original work

    Gary Detlefs 于 2011 年在 OEIS A008365 提出四余数猜想。Eiver Rodríguez 已登记 n = 17 的反例。本题复验已知反例，原文、既有证明和形式化目标见下列参考资料。

## Definitions and assumptions

    n 是正自然数。素因子 p 取自然数，满足 p 为素数且 p 整除 n。下界 13 包含等号。n = 1 时素因子条件空真，余数为 1。
