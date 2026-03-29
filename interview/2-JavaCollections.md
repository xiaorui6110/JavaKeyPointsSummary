# Java 集合

> xiaorui，自己结合经历进行面试常见知识点的简要归纳与总结。

## ArrayList 与 LinkedList

1. 数据结构：动态数组（Object[]）；双向链表（Node: prev/next/item）
2. 内存分配：连续内存；分散内存
3. 性能差异：随机访问 O(1)，指定位置插入删除 O(n)，尾部 O(1)；随机访问 O(n)，头尾插入删除 O(1)，指定位置 O(n)
4. 扩容机制：初始容量 10，扩容为原容量的 1.5 倍；无扩容机制，动态分配节点
5. 线程安全：非线程安全
6. 适用场景：读多写少，随机访问频繁；写多读少，插入删除频繁

源码分析：
- https://javaguide.cn/java/collection/arraylist-source-code.html
- https://javaguide.cn/java/collection/linkedlist-source-code.html

## HashMap

- 底层是一个数组，结合链表和红黑树解决冲突
- 默认初始容量为 16，负载因子为 0.75，容量 *2
- 链表长度超过 8 且数组长度大于等于 64 时转红黑树；树中节点少于 6 时退化回链表
- 允许一个 null key。存的时候会把 null key 的 hash 值当成 0，固定放在数组下标 0 的位置
- 高层调用链：put(K key, V value) → putVal(hash(key), key, value, false, true)

> put() 首先计算 hash 和桶索引：若桶空则直接插入；若不空则遍历链表或在树中插入/替换；
> 插入后更新 size 并在必要时触发扩容或链表转树。JDK8 引入尾插与树化，保证极端情况下查找复杂度为 O(log n)。  

### HashMap 的长度为什么是 2 的幂次方

- 位运算效率更高：位运算(&)比取余运算(%)更高效。当长度为 2 的幂次方时，hash % length 等价于 hash & (length - 1)
- 可以更好地保证哈希值的均匀分布：扩容之后，在旧数组元素 hash 值比较均匀的情况下，新数组元素也会被分配的比较均匀，最好的情况是会有一半在新数组的前半部分，一半在新数组后半部分。
- 扩容机制变得简单和高效：扩容后只需检查哈希值高位的变化来决定元素的新位置，要么位置不变（高位为 0），要么就是移动到新位置（高位为 1，原索引位置+原容量）

源码分析：https://javaguide.cn/java/collection/hashmap-source-code.html

## ConcurrentHashMap

### 1.7 分段锁（ReentrantLock）

- 由 Segment 和 HashEntry 数组结构组成（Segment 继承了 ReentrantLock，是一种可重入锁，扮演锁的角色。HashEntry 用于存储键值对数据）
- 一个 ConcurrentHashMap 里包含一个 Segment 数组，Segment 的个数一旦初始化就不能改变（Segment 数组的大小默认是 16，默认可以同时支持 16 个线程并发写）
- 采用拉链法，解决 hash 碰撞
- 在计算 size 时先尝试三次不加锁，因为加锁代价太高了，把 16 个 Segment 全锁住，等于整个 map 暂停服务，但不一致时需要加锁计算（乐观）
- 每个 Segment 中包含一个 HashMap，当某个 Segment 内的 HashMap 达到扩容阈值时，单独为该 Segment 进行扩容，不会影响其他 Segment（每个 Segment 维护自己的负载因子，整体的 ConcurrentHashMap 并不是一次性全部扩容）

### 1.8 节点级锁（CAS + synchronized）

- 采用 Node + CAS + synchronized 来保证并发安全，数据结构跟 HashMap 的类似，数组+链表/红黑二叉树
- 锁粒度细化到数组每个槽位，插入时先用 CAS 无锁尝试插到数组位置，冲突了才用 synchronized，而且只锁链表或树的头节点，其他线程照样可以操作别的 bucket，并发度大大增加
- 采用拉链法结合红黑树（链表长度超过一定阈值时，将链表转换为红黑树），解决 hash 碰撞
- 直接计算返回结果，采用类似 LongAdder 的思想。累加不再基于一个成员变量，而是创建一个数组 CounterCells，每个线程在自己对应的下标地方进行累加，最后把数组里面的数据统一，得出最终的值（分而治之）。
- 当任意位置的元素超过阈值时，整个数组都会被扩容。扩容时通过 CAS 操作确保线程安全，避免了锁住整个数组（引入了渐进式扩容机制，多个线程可以同时帮助完成扩容操作）

> ConcurrentHashMap 的 key 和 value 不能为 null 主要是为了避免二义性。
> 与此形成对比的是，HashMap 可以存储 null 的 key 和 value，但 null 作为键只能有一个，null 作为值可以有多个。
> 如果传入 null 作为参数，就会返回 hash 值为 0 的位置的值。

源码分析：https://javaguide.cn/java/collection/concurrent-hash-map-source-code.html

## Java集合使用注意事项总结

1. 判断所有集合内部的元素是否为空，使用 isEmpty() 方法，而不是 size()==0 的方式
2. 在使用 java.util.stream.Collectors 类的 toMap() 方法转为 Map 集合时，一定要注意当 value 为 null 时会抛 NPE 异常
3. 不要在 foreach 循环里进行元素的 remove/add 操作。remove 元素请使用 Iterator 方式，如果并发操作，需要对 Iterator 对象加锁
4. 可以利用 Set 元素唯一的特性，可以快速对一个集合进行去重操作，避免使用 List 的 contains() 进行遍历去重或者判断包含操作
5. 使用集合转数组的方法，必须使用集合的 toArray(T[] array)，传入的是类型完全一致、长度为 0 的空数组
6. 使用工具类 Arrays.asList() 把数组转换成集合时，不能使用其修改集合相关的方法， 它的 add/remove/clear 方法会抛出 UnsupportedOperationException 异常

更多参考：`source/阿里巴巴Java开发手册终极版v1.3.0.docx`