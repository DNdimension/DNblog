---
title: cf61E题解
categories:
  - CodeDrill
  - 题解
date: 2026-11-27 13:30:05
tags:
  - 排序
  - 树状数组
---
[Enemy is weak](https://codeforces.com/contest/61/problem/E)

# 分析
对于每个数，使他作为中间数，只要求他同时作为多少个数的逆序和有多少个逆序即可  
求逆序对：  
1. 归并排序  
2. 树状数组