# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Ramsey equality for the balanced double star with fourteen leaves at each centre

## Original statement

    Does $R^3_2(D(14,14))=30$? Equivalently, must every three-colouring of the edges of $K_{30}$ contain a copy of $D(14,14)$ whose edges all omit one common colour? Prove this assertion or give a three-colouring of $K_{30}$ that avoids every such copy.

## Source or original work

    Amir Khamseh and Mohammad Hassan Safareh, “On (t–1)-chromatic Ramsey number of double stars”, arXiv:2612.18292v1, 11 December 2026. Page 7, Section 9, Problem 9.1, second sentence, the case with fourteen leaves at each centre.

## Definitions and assumptions

    The tree $D(14,14)$ consists of two adjacent centres with fourteen distinct leaves attached to each centre. The two leaf sets are disjoint. A three-colouring assigns a colour from $\{0,1,2\}$ to each edge of the complete graph, and colours may be unused. A copy is an ordinary subgraph and may have additional host edges among its vertices. The omitted colour may depend on the colouring and the copy. The Ramsey number $R^3_2(D(14,14))$ is the least order at which every three-colouring contains such a copy. Since the tree has thirty vertices, the order lower bound is $R^3_2(D(14,14))\ge 30$.

## Source attribution

Authors: Amir Khamseh, Mohammad Hassan Safareh

Location: Page seven, section nine, second sentence of Problem Nine dot One, the case with fourteen leaves at each centre

Amir Khamseh and Mohammad Hassan Safareh posed the equality question and established the order lower bound. Trureturing's strict spanning excess theorem supplies a counterexample at fourteen leaves per centre.
Amir Khamseh 与 Mohammad Hassan Safareh 提出取等问题并建立了阶数下界。Trureturing 的生成阶严格超额定理给出了每侧十四叶时的反例。

Previous manuscript commit: `a64a112f83840fb8b5f40c66e232f5ac43797c00`

## 中文题面

$R^3_2(D(14,14))=30$ 是否成立？等价地，完全图 $K_{30}$ 的每种三边染色是否都含有一个 $D(14,14)$ 副本，且有一种颜色在该副本的所有边上都未出现？请证明该断言，或给出一种避开所有此类副本的 $K_{30}$ 三边染色。

## 中文来源说明

Amir Khamseh 与 Mohammad Hassan Safareh，《On (t–1)-chromatic Ramsey number of double stars》，arXiv:2612.18292v1，2026 年 12 月 11 日。第 7 页第 9 节 Problem 9.1 第二句，每侧十四叶的情形。
