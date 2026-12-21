---
title: 数据库架构演进：从单机 MySQL 到集群、分库分表与分布式数据库
date: 2026-12-21 15:30:00 +0800
categories: [数据库]
tags: [ShardingSphere, 架构]
description: 以电商订单系统为例，讲清 MySQL 从单机、主从复制、高可用集群到分库分表和分布式数据库的演进过程与选型。
mermaid: true
comments: true
toc: true
---

几乎每个后端程序员都经历过这种错觉：刚搭好两库四表，盯着库里整整齐齐的 `orders_0` 到 `orders_3`，觉得自己离大厂架构师只差一张工牌——直到某天巡检，发现有一半的表是空的。

更常见的是另一种情况：业务日活才几万，团队就开始焦虑“单表快 500 万行了，是不是该分库分表了？”结果花两个月把系统拆得七零八落，跨库 JOIN 查不动、分布式事务天天对账，最后复盘才发现，当初拖慢页面的只是一个漏掉的联合索引。

数据库架构演进从来不是为了集齐架构图上的所有方框，而是**业务遇到瓶颈所做的必要升级**。这篇文章不背八股定义，我们就拿一个电商订单系统当例子，从单台 MySQL 开始，看它在流量暴涨的过程里，是怎么一步步被逼出集群、分库分表，最后走到分布式数据库的。

## 一、先别急着拆：单机 MySQL 其实很能打

项目刚上线时，世界非常美好：一台 Spring Boot 服务连着一台单机 MySQL，用户表、订单表、商品表全在一个实例里。

```mermaid
flowchart TB
    Client["客户端"] --> App["Spring Boot 应用"]
    App --> DB[("单机 MySQL<br/>user / orders / product")]
```

这段蜜月期的体验好到让人舍不得离开：本地事务天然可靠，跨表 JOIN、分页、聚合一把梭，部署维护也只需盯一台机器。

问题在于，单机数据库有两个绕不开的问题：**资源有上限**（CPU、内存、磁盘 I/O 全压在一台机器上），以及**存在单点故障**（这台机器一宕机，整个系统当场停摆）。

### “超过 500 万 / 2000 万就必须分表”是真的吗？

不是。这个流传极广的数字只能算经验闲聊，不能当架构触发线。决定单机 MySQL 撑不撑得住的，不是一个孤零零的行数，而是下面这些真实指标：

| **观察维度** | **真正要盯的信号**                                          |
| ------------ | ----------------------------------------------------------- |
| 数据规模     | 单表数据和索引占用的磁盘空间（GB 级而非单纯行数）           |
| 查询性能     | 慢 SQL 耗时、P95 / P99 响应时间                             |
| 计算与缓存   | CPU 是否长期贴着上限跑；InnoDB Buffer Pool 能否装下热点数据 |
| 磁盘 I/O     | IOPS、磁盘延迟和吞吐量                                      |
| 写入与连接   | TPS、锁等待、活跃连接数及连接池等待时间                     |
| 复制与增长   | 从库是否开始追不上主库；未来半年到一年的数据增量            |

在动“拆库拆表”这个大工程之前，正确的顺序永远是先榨干单机：<mark>排查慢 SQL 和失效索引 → 优化深分页、缩短长事务、调好连接池 → 给商品详情这类热点读请求加上 Redis 缓存。</mark>MySQL 原生分区表有时也能帮历史数据做归档和分区裁剪，不过它依然挤在同一个实例里，不能替代真正的跨实例扩容。

大多数中小型项目，走到“合理索引 + Redis 缓存”这一步，其实就已经稳稳够用了。真正逼我们继续往下走的，通常是两个实在躲不掉的痛点：**读请求多到单机快喘不过气**，或者**老板半夜打电话问你“数据库机器坏了怎么办”**。

## 二、主库挂了怎么办？复制、读写分离与高可用

为了不让单机彻底“一挂全挂”，也为了分担越来越多的查询流量，我们搭起了三台 MySQL：一台主库负责读写，两台从库负责把主库的数据同步过来。

### 2.1 数据是怎么从主库跑到从库的？

```mermaid
flowchart TB
    subgraph Master["MySQL 主库"]
        TX["执行 INSERT / UPDATE"] --> BL["写入 Binary Log"]
    end
    BL -->|网络传输| R["从库接收复制事件"]
    subgraph Replica["MySQL 从库"]
        R --> RL["写入 Relay Log"]
        RL --> AP["Applier 应用线程重放"]
        AP --> DATA["更新从库数据"]
    end
```

步骤很直白：主库提交事务并写 Binlog，从库拉取事件落到 Relay Log，再由应用线程一条条重放，逐步追平主库。

根据“主库什么时候敢告诉客户端写成功”，MySQL 常见三种复制语义：

| **复制模式** | **主库返回成功的条件**             | **现实权衡**                                              |
| ------------ | ---------------------------------- | --------------------------------------------------------- |
| 异步复制     | 主库自己提交完就行，不等从库       | 延迟最低，但主库挂掉时可能丢数据                          |
| 半同步复制   | 至少指定数量的从库确认**收到**事件 | 更安全，但收到 ≠ 从库已经执行完；等待超时还可能退化为异步 |
| 同步复制     | 等配置要求的副本达到指定同步条件   | 数据最稳，写入耗时也最高                                  |

### 2.2 读写分离刚上线，就撞上“订单凭空消失”

电商业务里，逛商品、翻历史订单的读请求远多于下单写入。于是我们顺理成章引入读写分离（常用 ShardingSphere、ProxySQL 或应用层动态数据源）：写请求打主库，读请求分给两台从库。

上线第一天，客服就被打爆了：**用户刚提示下单成功，跳转订单详情页却显示“订单不存在”。**

```mermaid
sequenceDiagram
    actor U as 用户
    participant M as MySQL 主库
    participant S as MySQL 从库
    U->>M: 提交订单
    M-->>U: 写入成功，返回下单完成
    Note over M,S: Binlog 还在路上 / 尚未重放完成
    U->>S: 立刻查询订单详情
    S-->>U: 查无此单！
```

这就是最经典的<mark>主从复制延迟</mark>。它没法靠祈祷消除，只能在业务上按**能否接受看到旧数据**来分流：

| **业务场景**           | **推荐读哪台**             |
| ---------------------- | -------------------------- |
| 商品详情               | 从库或缓存                 |
| 历史订单               | 从库                       |
| 刚创建的订单详情       | 主库（或按复制位点等追赶） |
| 支付状态确认、账户余额 | 主库                       |
| 后台统计报表           | 从库或独立分析库           |

同时要盯着从库延迟监控，一旦某台从库落后太久，及时把它踢出读流量池。

### 2.3 主从复制 ≠ 自动故障转移

很多人搭完一主两从就觉得高枕无忧了，直到某天主库真的宕机才回过神：**两台从库只是静静地坐在那儿同步数据，没人负责把其中一个扶正成新主库，也没人通知应用改地址。**

想实现自动选主和切流，得请出高可用集群。MySQL 官方给出的主流答案是 **InnoDB Cluster**（通常推荐单主模式），核心由四件套组成：

- **MySQL Server**：老老实实存数据、跑 SQL。
- **Group Replication（组复制）**：成员管理、故障检测、自动选主。
- **MySQL Router**：连接路由层，对应用屏蔽“现在谁是主库”。
- **MySQL Shell**：部署和管理集群的工具。

```mermaid
flowchart TB
    App["Spring Boot"] --> Router["MySQL Router"]
    Router --> P["节点 A：Primary（宕机）"]
    Router -.->|选主后切换流量| S1["节点 B：Secondary → 新 Primary"]
    Router --> S2["节点 C：Secondary"]
    P <-.->|Group Replication| S1
    S1 <-->|Group Replication| S2
    S2 <-.->|Group Replication| P
```

三节点集群里挂掉一台，只要剩下两台能凑成多数派，就会自动选出新主库，Router 把新连接导过去。当然，那些正卡在断线瞬间的事务和连接，依然要靠**应用层重试**和**异常处理兜底**。

顺手把高可用选型里绕不开的两个指标也立在这里——它们经常被当成宣传口号，其实都是需要**通过架构设计和故障演练去验证的目标**，而不是装了组件就自动达成的承诺：

- **RPO（恢复点目标）**：故障时最多能忍受丢多少数据。比如 `RPO = 5 秒`，意味着设计目标是最多丢约 5 秒内的变更。
- **RTO（恢复时间目标）**：出事后最多多久必须恢复服务。比如 `RTO = 30 秒`，意味着半分钟内得重新对外服务。

还有一句血泪忠告：**高可用集群防机器坏掉，绝不防手滑误删。** 主从复制是个极其忠诚的跟班——你在主库手滑敲下 `DROP TABLE`，它会贴心地在几毫秒内帮你把所有节点的表一起删干净。所以定期备份和恢复演练永远不能省。

| **方案**             | **写入模式**       | **自动故障转移**   | **特点与取舍**                                               |
| -------------------- | ------------------ | ------------------ | ------------------------------------------------------------ |
| MySQL 主从复制       | 单主               | 需要额外组件       | 最基础，单独部署扛不住主库故障                               |
| MySQL InnoDB Cluster | 单主（推荐）或多主 | 支持               | 官方套件，三节点可容忍一节点宕机                             |
| PXC / Galera         | 多主               | 支持（需配合路由） | 基于写集复制与冲突认证；并发改同一行可能提交失败需重试，多主不等于写入线性翻倍 |
| PostgreSQL + Patroni | 单主               | 支持               | PG 默认异步流复制（也支持同步）+ Patroni 选主 + etcd 存拓扑 + HAProxy 路由 |

说到这里，读压力和单点故障都治好了。但你很快会发现一个残酷事实：InnoDB Cluster 的三台机器存的是**同一份数据**，有效存储容量并没有变成三倍，所有的写请求也依然压在唯一那台 Primary 身上。等订单涨到单机写不动、硬盘和内存也塞不下时，我们才真正来到分水岭。

## 三、写也扛不住了：拆分的四种姿势与分片算法

走到这一步，必须把两个最容易混的概念彻底分开：

```text
复制 Replication（解决高可用与读压力）：
服务器 A：[1 2 3 4 5 6]
服务器 B：[1 2 3 4 5 6]
服务器 C：[1 2 3 4 5 6]

分片 Sharding（解决容量与写压力）：
服务器 A：[1 2]
服务器 B：[3 4]
服务器 C：[5 6]
```

**复制是把同一份数据抄给多台机器，分片是把不同的数据拆到不同机器。** 前者买安心和读能力，后者买空间和写能力。

### 3.1 分拆的四个象限

分库分表说白了就两步——竖着分业务/字段（垂直拆分），横着分数据行（水平拆分）：

```mermaid
flowchart TB
    Root["分库分表"] --> V["垂直拆分"]
    Root --> H["水平拆分"]
    V --> VD["垂直分库：按业务模块"]
    V --> VT["垂直分表：按冷热字段"]
    H --> HD["水平分库：按行拆到多实例"]
    H --> HT["水平分表：按行拆到多张表"]
```

- **垂直分库**：把 `mall_db` 按业务域拆成 `user_db`、`product_db`、`order_db`，通常和微服务、DDD 边界同步演进。好处是业务解耦、各自扩容；代价是原本一条 SQL 的跨业务 JOIN 变成了跨服务调用和分布式事务。
- **垂直分表**：本质是**冷热字段分离**。比如 `user` 表里 `username`、`avatar`、`phone` 天天查，而 `introduction`、`extended_info` 这种大文本一年翻不了两次，拆成 `user` 和 `user_profile` 后，热点查询不用再拖着大字段跑。
- **水平分表**：表结构不变，把 800 万行 `orders` 拆成 `orders_0`～`orders_3`，每张表 200 万行。单表是轻快了，但如果四张表还挤在同一个 MySQL 实例里，CPU、内存、磁盘 I/O 依然还是同一份瓶颈。
- **水平分库**：真正把不同数据行分散到**不同物理/独立 MySQL 实例**（比如实例 A 存 `order_0`，实例 B 存 `order_1`），这才算同时拆开了存储容量、连接数、CPU 和磁盘 I/O。

> **高频踩坑提示**：很多人兴冲冲建了 `order_db_0` 和 `order_db_1`，上线后一看监控，磁盘 I/O 还是爆红——因为两个库跑在**同一个 MySQL 实例**里。建两个 schema 叫逻辑分组，不叫资源扩容。

### 3.2 动手写路由之前，先选好分片算法

决定“这条订单到底该去哪张表、哪个库”，常见有五种思路：

1. **Hash 取模分片**：比如 `userId % 4`。算得快、分布均匀，但有个硬伤——以后从 4 片扩到 8 片时，<mark>绝大部分旧数据的位置都会变，迁移很痛。</mark>
2. **Range 范围分片**：比如 ID `1~100 万` 去 DB0，`100 万+1~200 万` 去 DB1。范围查询舒服，扩容只需往后追加区间；<mark>但自增 ID 会让最新那台库疯狂承接写入热点。</mark>
3. **时间分片**：按月建表（如 `order_log_202611`、`order_log_202612`）。非常适合操作审计日志、设备上报记录和历史流水，归档删旧表极其痛快，缺点同样是**当月表**吃下绝大部分新写入。
4. **一致性 Hash**：把数据和节点都映射到一个逻辑 Hash 环上，再配合虚拟节点把分布打均匀。增删节点时只需迁走相邻一小段环上的数据，不用像直接取模那样全盘洗牌，不过依然不太擅长范围查询。
5. **逻辑分片 + 映射表**：先用固定算法把数据哈希到比如 `1024` 个逻辑分片里，再查一张映射表决定“哪些逻辑分片归哪个 MySQL 节点”。2 个节点时各管 `0~511`、`512~1023`；加第 3 个节点时，把部分逻辑分片改指到新节点并迁数据就行，路由公式永远不用改——代价是需要多维护一套映射元数据和迁移工具。

| **算法**     | **数据均衡性**     | **范围查询**   | **扩容灵活性** |
| ------------ | ------------------ | -------------- | -------------- |
| Hash 取模    | 较好               | 较差           | 较差           |
| Range 范围   | 取决于数据分布     | 好             | 较好           |
| 时间分片     | 易出现当期热点     | 好             | 较好           |
| 一致性 Hash  | 取决于虚拟节点设计 | 较差           | 好             |
| 逻辑分片映射 | 可通过调度改善     | 取决于分片规则 | 好             |

## 四、两库四表实战：先踩一个“一半表都是空的”大坑

理论看顺了，我们真给电商订单系统搭一个**两库四表**架构：2 个独立 MySQL 实例（`order_db_0`、`order_db_1`），每个库下放 4 张物理表（`orders_0`～`orders_3`），合计 8 张物理表。

### 4.1 选分片键：别光看谁是主键

分片键（Sharding Key）通常要同时满足：**高区分度、分布均匀、频繁出现在查询条件里、创建后尽量不再修改**。订单系统里常见候选是这四个：

| **候选分片键** | **好处**             | **隐患**                     |
| -------------- | -------------------- | ---------------------------- |
| `user_id`      | 查“我的订单”精准命中 | 超级买家可能造成热点         |
| `order_id`     | 查单笔订单极快       | 查某用户的全部订单要扫全片   |
| `merchant_id`  | 商家后台查单方便     | 头部大商家容易把某个分片撑爆 |
| `create_time`  | 归档历史数据省事     | 最新时间段写入最猛           |

因为线上最频繁的动作是用户翻自己的订单列表，这里我们选定 `user_id`。

### 4.2 先看一眼最经典的翻车代码

不少人直觉会这么写路由：

```java
// 反面教材：不要这么写！
int dbIndex = (int) (userId % 2);
int tableIndex = (int) (userId % 4);
```

看起来挺工整对吧？实际跑起来会吓你一跳——因为 `2` 和 `4` 存在倍数关系，奇数永远只进库 1 的奇数表，偶数永远只进库 0 的偶数表：

- `order_db_0`：只命中 `orders_0`、`orders_2`（**`orders_1`、`orders_3` 永远是空的**）
- `order_db_1`：只命中 `orders_1`、`orders_3`（**`orders_0`、`orders_2` 永远是空的**）

8 张物理表，有一半彻底沦为装饰品。

> 设计完路由公式，永远要拿一组连续 ID 跑一遍，验证每个物理分片是否都能被覆盖。
{: .prompt-info }

正确的两库四表写法是**先算出全局分片号（0～7），再拆成库号和表号**：

```java
public class ShardingRouter {

    private static final int DB_COUNT = 2;
    private static final int TABLE_COUNT = 4;

    public static String route(long userId) {
        // 先计算全局分片编号：0 ~ 7（JDK 9+ 的 Math.floorMod(long, int) 返回 int）
        int shard = Math.floorMod(userId, DB_COUNT * TABLE_COUNT);

        // 再拆解出库号（0 ~ 1）与表号（0 ~ 3）
        int dbIndex = shard / TABLE_COUNT;
        int tableIndex = shard % TABLE_COUNT;

        return "order_db_" + dbIndex + ".orders_" + tableIndex;
    }
}
```

带入 `userId = 101` 验算一下：`101 % 8 = 5`，库号 `5 / 4 = 1`，表号 `5 % 4 = 1`，稳稳落在 `order_db_1.orders_1`。

| **全局分片号** | **目标数据库** | **目标物理表**           |
| -------------- | -------------- | ------------------------ |
| 0 / 1 / 2 / 3  | `order_db_0`   | `orders_0` ～ `orders_3` |
| 4 / 5 / 6 / 7  | `order_db_1`   | `orders_0` ～ `orders_3` |

### 4.3 怎么让业务代码假装还是在查一张 `orders` 表？

业务层肯定不想天天手动拼接 `orders_1`。在 Java 生态里，最常见的是请出 **Apache ShardingSphere**，它提供两种接入形态：

| **对比维度** | **ShardingSphere-JDBC**                | **ShardingSphere-Proxy**            |
| ------------ | -------------------------------------- | ----------------------------------- |
| 部署方式     | 内嵌进 Spring Boot / MyBatis-Plus 进程 | 作为独立代理服务部署                |
| 语言支持     | 主要面向 Java                          | 多语言通吃（Java / Go / Python 等） |
| 网络路径     | 应用直连底层 MySQL，少一跳网络         | 经代理转发，多一层运维与高可用考量  |
| 配置与连接池 | 各应用实例各自维护连接池               | 方便统一管控连接和治理规则          |

不管哪种形态，你在代码里写下逻辑 SQL：

```sql
SELECT * FROM orders WHERE user_id = 101;
```

中间层内部都会默默走完一条固定流水线：**SQL 解析 → 提取分片键 `user_id = 101` → 计算路由 → 改写为物理 SQL → 实际执行 → 归并结果返回**。最终真正发到 `order_db_1` 上执行的，其实是 `SELECT * FROM orders_1 WHERE user_id = 101`。

恭喜你，写入终于被分散到了两台机器上。深吸一口气吧——因为真正让人头疼的连环噩梦，往往是从分完表这一刻才正式开场的。

## 五、拆完才发现，噩梦才刚刚开始

单机数据库最容易被低估的伟大之处，在于它悄悄帮你兜住了大量分布式问题。一旦拆分，这七颗雷会一颗接一颗炸出来：

### 5.1 自增主键撞车了

DB0 和 DB1 各自维护自己的自增 ID，很快就会出现两笔不同的订单同时叫 `10001`。必须换成全局唯一 ID：

| **方案**              | **核心特点**                  | **容易踩的坑**                                              |
| --------------------- | ----------------------------- | ----------------------------------------------------------- |
| Snowflake（雪花算法） | 性能高、趋势递增              | 需处理时钟回拨和机器 ID 冲突；注意**全局唯一 ≠ 能反查分片** |
| UUID                  | 生成零依赖                    | 随机无序，容易拖慢 InnoDB 聚簇索引写入                      |
| Leaf 号段模式         | 批量向数据库拿 ID，访问频率低 | 需额外维护号段服务                                          |
| Redis `INCR`          | 原子递增实现简单              | 要管持久化、容灾和重启恢复                                  |

经典的 64 位 Snowflake 结构很简单：`1 位符号位 + 41 位时间戳 + 10 位机器 ID + 12 位序列号`。

### 5.2 跨库 JOIN 变慢甚至跑不动

`orders` 落在了 `order_db_0`，`order_item` 却跑去了 `order_db_1`，一次关联查询得跨实例拉回数据再拼装。破解思路是**绑定表设计**：让 `order_item` 冗余一份 `user_id`，采用和 `orders` 完全一致的分片规则，确保同一个用户的订单头和明细永远住在同一个库的同一张分片编号里，把跨库 JOIN 变回本地 JOIN。ShardingSphere 里也直接支持绑定表配置来避免无效路由组合。

**`ShardingSphere` 配置示例**
以 Spring Boot 配置为例，核心是在 `binding-tables` 中把两张表编入同一组：

```yaml
spring:
  shardingsphere:
    rules:
      sharding:
        binding-tables:
          - orders,order_item
        tables:
          orders:
            actual-data-nodes: order_db_${0..1}.orders_${0..1}
            database-strategy:
              standard:
                sharding-column: user_id
                sharding-algorithm-name: db-inline
            table-strategy:
              standard:
                sharding-column: user_id
                sharding-algorithm-name: table-inline
          order_item:
            actual-data-nodes: order_db_${0..1}.order_item_${0..1}
            database-strategy:
              standard:
                sharding-column: user_id
                sharding-algorithm-name: db-inline
            table-strategy:
              standard:
                sharding-column: user_id
                sharding-algorithm-name: table-inline
```

> 1. **分片规则完全一致**：两张表的分片键、分片算法、分片数量必须相同。`order_item` 冗余的 `user_id` 要与 `orders` 的 `user_id` 值一致，且两边都按同一个 `user_id` 列、同一种算法分片。若 `orders` 按 `user_id % 2` 分、`order_item` 按 `order_id % 2` 分，绑定表配置了也会路由错位，导致结果缺失或错误。
> 2. **关联条件要命中分片键**：SQL 的关联条件应基于分片键。若写成 `ON o.order_id = i.order_id` 而分片键是 `user_id`，路由优化无法生效，仍会退化为笛卡尔积或跨库关联。除非 `order_id` 与 `user_id` 存在稳定路由映射（如 `order_id` 内嵌 `user_id` 哈希），否则绑定表也救不了这次 JOIN。
{: .prompt-warning }



### 5.3 不带分片键的查询触发“广播风暴”

按 `user_id` 分的片，结果客服只给了你一个 `order_id`：

```sql
SELECT * FROM orders WHERE order_id = 202612210001;
```

中间件不知道它在哪，只好把请求复制给所有分片一起扫一遍再归并。常用补救有四招：接口尽量同时带上 `user_id`；建一张 `order_id -> user_id` 的路由索引表；在生成 `order_id` 时直接把逻辑分片号编码进 ID 位里；或者干脆把复杂检索扔给独立的搜索/查询系统。

### 5.4 深分页直接把内存打爆

执行 `SELECT * FROM orders ORDER BY create_time DESC, id DESC LIMIT 10000, 20;` 时，如果只有 4 个分片，中间件就得让**每个分片都查回最多 10020 条数据**，在应用侧汇总全局排序，再狠狠丢掉前 10000 条只留 20 条。

应对方式是限制最大翻页深度，或者改用**游标分页**（携带上一页最后一条的时间和 ID 往后翻）：

```sql
SELECT *
FROM orders
WHERE user_id = 101
  AND (
      create_time < :lastTime
      OR (create_time = :lastTime AND id < :lastId)
  )
ORDER BY create_time DESC, id DESC
LIMIT 20;
```

### 5.5 `@Transactional` 突然不管用了

以前在单机上，`orderMapper.insert(order)` 和 `stockMapper.deduct(productId)` 往一个 `@Transactional` 里一包就稳了。拆成订单库和库存库两台实例后，订单插进去了、扣库存报错，Spring 的单数据源本地事务完全回滚不了对面库的数据。

这时候只能按一致性要求挑一种分布式事务方案：

| **方案**             | **一致性机制**                    | **典型适用场景**                           |
| -------------------- | --------------------------------- | ------------------------------------------ |
| XA                   | 两阶段提交                        | 确实需要强原子提交的跨库操作               |
| TCC                  | Try / Confirm / Cancel            | 能做资源预留和冻结的核心交易               |
| Saga                 | 正向步骤 + 反向补偿               | 流程长、涉及多服务的复杂业务               |
| 事务消息             | 消息驱动最终一致性（如 RocketMQ） | 异步解耦业务，必须配合幂等、重试与状态校验 |
| Outbox（本地消息表） | 本地事务同时写业务表和事件表      | 需要可靠发事件的场景                       |

### 5.6 数据倾斜：分了库还是有一台累趴

如果当初选了 `merchant_id` 当分片键，三个普通分片各存 100 万单，结果撞上一个头部大商家，把 900 万单全灌进了第 4 个分片。解法无非是换分片键或上组合键、把超级租户拎出来单独分片、对热点做二次拆分，再叠加缓存、限流与异步削峰。

### 5.7 还要咬牙面对：下次再扩容怎么迁数据？

当初的 `user_id % 2` 撑不住了，想扩成 `user_id % 4`。你看，哪怕只看四条数据，一半的路由就全乱了：

| **user_id** | **原分片（% 2）** | **新分片（% 4）** |
| ----------- | ----------------- | ----------------- |
| 100         | 0                 | 0                 |
| 101         | 1                 | 1                 |
| 102         | 0                 | **2（变了）**     |
| 103         | 1                 | **3（变了）**     |

直接改配置上线，老订单立马查无此单。生产里标准的在线平滑迁移流程是这样的：

1. 准备好新的目标分片集群。
2. 记录当前 Binlog 位点，跑存量数据全量迁移。
3. 开启 CDC 增量同步，持续把全量期间产生的新增/修改追到新集群。
4. 对新旧数据做一致性校验。
5. 短暂控制写入、等增量彻底追平。
6. 切换分片路由与业务流量，**同时保留回滚预案**。
7. 稳定观察一段时间后，再清理旧数据。

如果规模大到天天都要做在线重新分片，开源界还有 **Vitess** 这种重量级 MySQL 集群管理系统（通过 `VTGate` 做 SQL 路由、`VTTablet` 托管 MySQL、`Vindex` 定义分片规则、`VReplication` 内置在线重新分片与流量切换），专门把这套苦活做成了标准化运维体系。

### 5.8 拼起来：真正的生产环境长什么样？

回到文章开头的判断：**高可用集群和分库分表并不互斥。** 真正的生产环境很少傻乎乎拿两台单机 MySQL 硬扛分库，而是**每个逻辑分片内部，再套一套完整的高可用集群**：

```mermaid
flowchart TB
    Client["客户端"] --> LB["Nginx / 负载均衡"]
    LB --> App1["Spring Boot A"]
    LB --> App2["Spring Boot B"]
    App1 -.-> Cache["Redis 缓存 / RocketMQ 异步"]
    App2 -.-> Cache
    App1 --> SS["ShardingSphere（分片路由 / 改写 / 归并）"]
    App2 --> SS
    SS --> R0["MySQL Router 0"]
    SS --> R1["MySQL Router 1"]
    subgraph S0["逻辑分片 0（含 orders_0 ~ orders_3）"]
        R0 --> M0["Primary"]
        R0 --> S0A["Secondary"]
        R0 --> S0B["Secondary"]
        M0 <-.->|Group Replication| S0A
        S0A <--> S0B
        S0B <-.-> M0
    end
    subgraph S1["逻辑分片 1（含 orders_0 ~ orders_3）"]
        R1 --> M1["Primary"]
        R1 --> S1A["Secondary"]
        R1 --> S1B["Secondary"]
        M1 <-.->|Group Replication| S1A
        S1A <--> S1B
        S1B <-.-> M1
    end
```

数一数这个拓扑：**2 个逻辑分片、6 台数据库实例、8 张不计副本的物理订单表**。Nginx 分发应用流量，Redis 挡热点，RocketMQ 削峰解耦，ShardingSphere 管分片路由，MySQL Router 和 Group Replication 管每个分片内部的高可用。再往上，还得补齐代理层高可用、连接池容量规划、监控告警、备份恢复和定期故障演练。

盯完这张图，任何一个工程师心里多半都会冒出一个很诚实的念头：**“每次拆库都要我自己挑分片键、改写查询、造全局 ID、管绑定表、做跨库事务、折腾 CDC 迁移……能不能让数据库自己把这些脏活全包了？”**

## 六、把脏活甩给数据库：分布式数据库与最终选型

这正是分布式数据库（NewSQL）登场的理由：**把分片、动态扩容、多副本共识和分布式事务，从应用和中间件层统统下沉到数据库内核里。**

### 6.1 TiDB：兼容 MySQL 协议的分布式 SQL 代表

TiDB 把计算、调度和存储彻底拆开，长这样：

```mermaid
flowchart TB
    App["Java 应用"] --> LB["Load Balancer"]
    LB --> SQL1["TiDB Server（无状态 SQL 层）"]
    LB --> SQL2["TiDB Server（无状态 SQL 层）"]
    SQL1 --> KV1["TiKV 1（Region + Multi-Raft）"]
    SQL1 --> KV2["TiKV 2（Region + Multi-Raft）"]
    SQL2 --> KV2
    SQL2 --> KV3["TiKV 3（Region + Multi-Raft）"]
    PD["PD 调度集群<br/>元数据 / 时间戳 / 调度"] -.-> SQL1
    PD -.-> SQL2
    PD -.-> KV1
    PD -.-> KV2
    PD -.-> KV3
    KV3 -.-> TF["TiFlash（可选列存分析）"]
```

底层的 TiKV 按 Key Range 自动把数据切成 Region，再用 Multi-Raft 协议在多个节点间维护副本一致性；PD 集群管元数据、时间戳和调度平衡。对你来说，应用直接查逻辑表 `orders`，再也不用纠结 `orders_0` 还是 `orders_3`，也不用在代码里手写分片算法。

但“甩给数据库”不等于“什么都不用管”——索引设计不合理一样慢，写入热点一样会把某个 Region 顶爆，跨节点网络通信和分布式事务依然有实打实的成本。

### 6.2 OceanBase 与 MongoDB 的分片蓝图

除了 TiDB，国内企业核心交易系统里很常见 **OceanBase**。它采用 Shared-Nothing 架构，前端通过 `OBProxy` 接入，后台由多台 `OBServer` 组成，依靠 Paxos 协议维护多副本一致性，天然提供分布式事务、多租户资源隔离和水平扩展能力。

另外提一个非关系型但极具启发意义的标本——**MongoDB Sharded Cluster**：它用 `mongos` 做路由、Config Servers 存分片元数据，底下每一个 Shard 自己就是一个 Replica Set（副本集）。你一眼就能看出来，它和第五章我们拼出来的那套“分片 + 复制”生产拓扑，底层思路完全殊途同归。

### 6.3 走到最后，所有方案怎么选？

| **方案**                | **类型**           | **写入 / 故障转移**   | **是否内置数据分片** | **什么时候最值得选**                              |
| ----------------------- | ------------------ | --------------------- | -------------------- | ------------------------------------------------- |
| MySQL 主从复制          | 基础复制           | 单主 / 需额外组件     | 否                   | 预算紧、读压力先冒头的早期系统                    |
| MySQL InnoDB Cluster    | 高可用集群         | 单主为主 / 自动       | 否                   | 绝大部分中小型业务的稳妥高可用终点                |
| PXC / Galera            | 多主集群           | 多主 / 自动（配路由） | 否                   | 确有强多点写入需求且冲突可控的 MySQL 场景         |
| PostgreSQL + Patroni    | 高可用集群         | 单主 / 自动           | 否                   | PG 生态下的标准生产高可用架构                     |
| ShardingSphere          | 分片中间件         | 随底层库              | 需业务配置规则       | Java 项目、已有 MySQL/PG 要做渐进式拆分           |
| Vitess                  | MySQL 集群治理     | 依托底层集群          | 需配置 Vindex        | 大规模 MySQL 集群、频繁在线重新分片               |
| TiDB                    | 分布式 SQL 数据库  | 多分片 Leader / 自动  | 是（Region 管理）    | 希望平滑扩缩容、兼容 MySQL 生态、有分布式事务需求 |
| OceanBase               | 分布式关系型数据库 | 多分区 Leader / 自动  | 是（分区调度）       | 企业核心交易系统、多租户与高并发场景              |
| MongoDB Sharded Cluster | 文档型数据库       | 单片主从副本集 / 自动 | 是（配置 Shard Key） | 海量文档型数据存储与扩展                          |

分布式数据库听起来很香，但它不是免费午餐：起步机器成本更高、跨节点链路排查更复杂、团队要学习全新的内核脾气。如果你手里还是几百万订单、几十台并发的小团队，老老实实打磨单机或上套 InnoDB Cluster，往往比强行上一套分布式数据库省心十倍。

## 收尾：一张演进图收住全局

```mermaid
flowchart LR
    A["单机 MySQL"] --> B["SQL / 索引优化<br/>+ Redis 缓存"]
    B --> C["主从复制<br/>+ 读写分离"]
    C --> D["高可用集群<br/>（InnoDB Cluster）"]
    D --> E["垂直拆分<br/>（业务 / 冷热字段）"]
    E --> F["水平分库分表<br/>+ 高可用组合"]
    F --> G["分布式数据库<br/>（TiDB / OceanBase）"]
```

整条演进路上，记住这四句就够了：

- 别对着行号数字焦虑，永远先优化索引、缓存和慢 SQL，等真实指标报警再动手。
- 主从延迟、半同步退化、RPO/RTO 和“不防误删”，都是高可用里必须先想透的账。
- 分库分表从来不是把表拆碎就完事，全局 ID、跨库 JOIN、深分页、分布式事务、热点倾斜和在线迁数据，才是真正的成本大头。
- 最好的数据库架构不是框图最多的那套，而是**刚刚好托住当前业务、又给未来留出退路**的那套。

**复制解决可靠性，分片解决扩展性，路由解决数据定位，一致性协议解决多节点协调。**



## 官方参考资料

本篇文章主要参考以下技术文档，后续深入学习时建议优先阅读官方资料。

| 技术                | 官方文档                                                     |
| ------------------- | ------------------------------------------------------------ |
| MySQL 主从复制      | [Replication](https://dev.mysql.com/doc/refman/8.4/en/replication.html) |
| MySQL MGR           | [Group Replication](https://dev.mysql.com/doc/refman/8.4/en/group-replication.html) |
| MySQL 高可用集群    | [InnoDB Cluster](https://dev.mysql.com/doc/refman/8.0/en/mysql-innodb-cluster-introduction.html) |
| PXC                 | [Percona XtraDB Cluster](https://docs.percona.com/percona-operator-for-xtradb-cluster/latest/architecture.html) |
| PostgreSQL 高可用   | [Patroni](https://patroni.github.io/latest/) |
| ShardingSphere      | [官方架构文档](https://shardingsphere.apache.org/document/current/en/overview/) |
| ShardingSphere 路由 | [Route Engine](https://shardingsphere.apache.org/document/5.5.2/en/reference/sharding/route/) |
| Vitess              | [What Is Vitess](https://vitess.io/docs/24.0/overview/whatisvitess/) |
| TiDB                | [TiDB Architecture](https://docs.pingcap.com/tidb/dev/architecture/) |
| OceanBase           | [OceanBase Architecture](https://docs.oceanbase.com/oceanbase-database/V4.3.5-oceanbase-architecture) |
| MongoDB             | [Sharding Architecture](https://www.mongodb.com/docs/manual/sharding/) |

