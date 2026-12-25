---
title: 自习室预约怎么排，才能让最多人坐上？用 Java 讲透区间贪心
date: 2026-12-25 18:00:00 +0800
categories: [算法]
tags: [贪心]
description: 用自习室预约的场景讲透区间贪心：为什么按结束时间选、交换论证如何证明，以及力扣 435、646、452 三道题的等号边界。
comments: true
toc: true
---

早上8点，自习室只剩一个靠窗的座位，小明想从8点坐到12点，另外三位同学分别想坐9 ~ 10点、10 ~ 11点、11 ~ 12点。

如果先把座位给小明，整个上午就只能接一单，把8到9点空出来，反而能接三单。

这道题最容易想岔的地方就在这里，**我们要让尽可能多的人坐上，哪怕座位会空一会儿。**

## 先把预约规则说清楚

同一天、同一个座位，每人提交一份申请。所有申请都已收齐，还没人收到确认，每份申请只能整段接收或拒绝，不能挪动时间。

用半开区间 `[start, end)` 表示预约时间段，且 `start < end`，上一位10点离开，下一位10点就能坐下，所以两段首尾相接也算合法。

再给刚才那四份申请补上 E 和 F，看看你会怎么排：

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 316" role="img" aria-label="上午八点到下午一点，选中 B、D、E、F，跳过 A 和 C">
<rect width="760" height="316" rx="14" fill="#f6f8fc"/>
<g font-family="system-ui,sans-serif" font-size="15" text-anchor="middle" fill="#24364c">
<path d="M110 44v228" stroke="#d2dce8"/><text x="110" y="30">8:00</text>
<path d="M228 44v228" stroke="#d2dce8"/><text x="228" y="30">9:00</text>
<path d="M346 44v228" stroke="#d2dce8"/><text x="346" y="30">10:00</text>
<path d="M464 44v228" stroke="#d2dce8"/><text x="464" y="30">11:00</text>
<path d="M582 44v228" stroke="#d2dce8"/><text x="582" y="30">12:00</text>
<path d="M700 44v228" stroke="#d2dce8"/><text x="700" y="30">13:00</text>
<text x="50" y="69">A</text><rect x="110" y="49" width="472" height="29" rx="6" fill="#ffe5d2" stroke="#bd6530"/><text x="346" y="69">8:00–12:00</text>
<text x="50" y="107">B</text><rect x="228" y="87" width="118" height="29" rx="6" fill="#bcece1" stroke="#14806d"/><text x="287" y="107">9:00–10:00</text>
<text x="50" y="145">C</text><rect x="228" y="125" width="236" height="29" rx="6" fill="#ffe5d2" stroke="#bd6530"/><text x="346" y="145">9:00–11:00</text>
<text x="50" y="183">D</text><rect x="346" y="163" width="118" height="29" rx="6" fill="#bcece1" stroke="#14806d"/><text x="405" y="183">10:00–11:00</text>
<text x="50" y="221">E</text><rect x="464" y="201" width="118" height="29" rx="6" fill="#bcece1" stroke="#14806d"/><text x="523" y="221">11:00–12:00</text>
<text x="50" y="259">F</text><rect x="582" y="239" width="118" height="29" rx="6" fill="#bcece1" stroke="#14806d"/><text x="641" y="259">12:00–13:00</text>
<text x="380" y="298">选中 B、D、E、F　｜　跳过 A、C</text>
</g>
</svg>

## 为什么要看结束时间？

按开始时间排，A 最早到，选完它只能再接 F，明明有四个人能坐上，结果只安排了两个。

那就挑坐得最短的人？换一组申请试试：

| 申请 | 时间        | 时长     |
| ---- | ----------- | -------- |
| 甲   | 08:00–10:00 | 120 分钟 |
| 乙   | 09:30–10:30 | 60 分钟  |
| 丙   | 10:00–12:00 | 120 分钟 |

乙只坐一小时，却刚好跨过了 10 点，挡住了甲和丙，选甲和丙反而能接两单。

想象你正在给下一位同学发确认消息。他最关心的是“我几点能坐下？”这只取决于上一位**几点离开**。于是有了这条贪心规则。

> 在当前还能接受的申请里，每次选结束最早的那份。

### 怎样确定这一步不会选亏？

假设有人已经排出了一份人数最多的名单，第一位是 X，你找到所有申请里结束最早的 B，它离开的时间一定早于或等于 X。

把 X 换成 B，原来第二位能在 X 离开后坐下，当然也能在 B 离开后坐下，后面的人一个都不用动，名单长度保持不变，如果第一位本来就是 B，连换都省了。

这说明至少有一份最优名单以 B 开头，接下来只考虑 B 离开后能开始的申请，又回到了同一个问题，每一步都能这样换，这就是**交换论证**。

## 手算一遍，看看什么时候更新 lastEnd

把图里的申请按结束时间升序排好，结束时间相同时沿用图中的顺序，用 `lastEnd` 记录上一次**接受的预约**的结束时间。

| 申请 | 时段  | 判断         | 处理后 lastEnd | 已接人数 |
| ---- | ----- | ------------ | -------------- | -------- |
| B    | 9–10  | 座位空闲，接 | 10             | 1        |
| C    | 9–11  | 9 < 10，跳过 | 10             | 1        |
| D    | 10–11 | 10 ≥ 10，接  | 11             | 2        |
| A    | 8–12  | 8 < 11，跳过 | 11             | 2        |
| E    | 11–12 | 11 ≥ 11，接  | 12             | 3        |
| F    | 12–13 | 12 ≥ 12，接  | 13             | 4        |

最容易写错的是 C 这一行，你拒绝了 C，它就没占过座位，如果顺手把 `lastEnd` 改成 11，紧跟着的 D 就会被误拒，**比较时要找上一次选中的区间，不能直接拿排序后的上一行。**

## Java 实现

```java
public class Main {
    record Booking(String id, int start, int end) {}

    static List<String> select(Booking[] requests) {
        // 只排副本，保留调用方的申请顺序
        Booking[] sorted = requests.clone();
        Arrays.sort(sorted, Comparator.comparingInt(Booking::end));

        List<String> chosen = new ArrayList<>();
        int lastEnd = Integer.MIN_VALUE; // 让第一份申请一定能通过

        for (Booking b : sorted) {
            if (b.start() < lastEnd) {
                continue; // 被拒绝的申请不能推迟座位的空闲时间
            }
            chosen.add(b.id());
            lastEnd = b.end();
        }
        return chosen;
    }

    public static void main(String[] args) {
        Booking[] requests = {
            new Booking("A", 8, 12), new Booking("B", 9, 10),
            new Booking("C", 9, 11), new Booking("D", 10, 11),
            new Booking("E", 11, 12), new Booking("F", 12, 13)
        };
        List<String> chosen = select(requests);
        System.out.println(chosen);
        System.out.println("最多接受 " + chosen.size() + " 份预约");
    }
}
```

输出：

```
[B, D, E, F]
最多接受 4 份预约
```

排序花 O(n log n)，扫描花 O(n)，总时间复杂度为 **O(n log n)**，数组副本和结果列表占用 O(n) 空间，没有申请时，循环一次也不会执行，返回空列表。

## 三道同类题，先猜等号放哪边

下面的 Java 方法都可以直接放进上面的 Main 类，和主例不同，它们会直接排序传入的二维数组。

### 1. 同一座位重复预约，最少撤销几份预约？

同一座位已有四份待调整的预约 `[[1,2],[2,3],[3,4],[1,3]]`，首尾相接允许保留，最少撤掉几份，剩下的才互不冲突？

先想想，假如最多能留下三份，那最少得删几份？

**答案是 1**。删掉 `[1,3]` 就行，每份申请要么留下，要么撤销，所以最少删除数等于总数减去最多保留数。

```java
static int eraseOverlapIntervals(int[][] intervals) {
    Arrays.sort(intervals, Comparator.comparingInt(a -> a[1]));
    int kept = 0, lastEnd = Integer.MIN_VALUE;
    for (int[] a : intervals) {
        if (a[0] >= lastEnd) { // 恰好交接也能保留
            kept++;
            lastEnd = a[1];
        }
    }
    return intervals.length - kept;
}
```

### 2. 预约之间必须留出空档，最多接几单？

时间用整数表示，下一单的开始时间必须严格大于上一单的结束时间。给你 `[[1,2],[2,3],[3,4]]`，最多接几单？

**答案是 2**。选了第一单，第二单恰好从 2 开始，要跳过，第三单从 3 开始，可以接。

```java
static int findLongestChain(int[][] pairs) {
    Arrays.sort(pairs, Comparator.comparingInt(a -> a[1]));
    long lastEnd = Long.MIN_VALUE; // 严格大于时，最小 long 值也能通过首次比较
    int count = 0;
    for (int[] p : pairs) {
        if (p[0] > lastEnd) {
            count++;
            lastEnd = p[1];
        }
    }
    return count;
}
```

如果题目改成“至少留 10 分钟”，先统一成分钟，再判断 `start >= lastEnd + 10`，这里沿用上面的 long 类型，避免 int 加法溢出。

### 3. 一支箭能穿过多个气球，最少射几箭？

每个气球占据一个闭区间，在任意位置竖直射箭，碰到端点也能引爆。给你 `[[1,2],[2,3],[3,4]]`，最少需要几箭？

**答案是 2**。第一箭射在 2，能同时打中前两个气球，第三个从 3 开始，需要再射一箭。

为什么第一箭可以射在最早结束的气球的右端点？

假设原来有一箭在更靠左的位置打中了它，把这支箭右移到该端点，原先被它打中的气球左端点都在箭的左边或与原位置重合，右端点又都不早于这个最小右端点，所以一个也不会漏。

```java
static int findMinArrowShots(int[][] points) {
    Arrays.sort(points, Comparator.comparingInt(a -> a[1]));
    long arrow = Long.MIN_VALUE;
    int shots = 0;
    for (int[] p : points) {
        if (p[0] > arrow) { // 左端点等于箭的位置时，已经被打中了
            arrow = p[1];
            shots++;
        }
    }
    return shots;
}
```

第二题和第三题的代码几乎一样，试试用自己的话说出 `>` 的含义，第二题中，等号意味着**不能再接一单**，第三题中，等号意味着**不用再射一箭**。

## 下次遇到区间题，先问这两个问题

**目标是什么？** 如果每接一单都算一分，单个座位可以按结束时间贪心，如果改成最大化使用时长，开头的小明一个人就能坐满四小时，三位短预约加起来只有三小时，这时可以考虑加权区间调度，用动态规划比较接与不接的收益。

**两个区间在同一时刻交接，算冲突吗？** 拿 `[1,2]` 和 `[2,3]` 当测试数据，允许交接就能接两单，必须留空档就只能接一单，换成闭区间气球则一箭就够，想清楚这两个区间，代码里的等号就好放了。

## 对应练习与参考题面

- [力扣 435 · 无重叠区间](https://leetcode.cn/problems/non-overlapping-intervals/)
- [力扣 646 · 最长数对链](https://leetcode.cn/problems/maximum-length-of-pair-chain/)
- [力扣 452 · 用最少数量的箭引爆气球](https://leetcode.cn/problems/minimum-number-of-arrows-to-burst-balloons/)
