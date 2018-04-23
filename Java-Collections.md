### ArrayList -> Object [ ]

### LinkedList -> Node 链表

线性表

* 顺序组 ArrayList 

* 链表 
1. 循环链表 
2. 双向链表表 
3. 双向链表 LinkedList 

oldCapacity + (oldCapacity >> 1)，相当于扩容1.5倍

Time complexity O(n), O(1),

底层数组存/取元素效率非常的高(get/set)，时间复杂度是O(1)，而查找，插入和删除元素效率似乎不太高，时间复杂度为O(n)

String -> char [ ]

### ArrayList VS Vector

1、Vector是线程安全的，ArrayList不是线程安全的。With synchronized keyword in manipulation method.

2、ArrayList在底层数组不够用时在原来的基础上扩展0.5倍，Vector是扩展1倍。

和ArrayList和Vector一样，同样的类似关系的类还有HashMap和HashTable，StringBuilder和StringBuffer，后者是前者线程安全版本的实现


### HashMap -> Node<k,v> table 

initializing a Node[ ] with length of 16, (int size = 0 )

`putVal(hash(key), key, value, false, evict);`  计算key的hash值，算出元素在底层数组中的下标位置

The node object in the table array becoming LinkedList when hash(key) function return with existing array index(index conflict)

if the size of single node > 8 

` TREEIFY_THRESHOLD = 8;
if (binCount >= TREEIFY_THRESHOLD - 1) //当binCount>=TREEIFY_THRESHOLD-1
      treeifyBin(tab, hash);//把链表转化为红黑树` 

HashMap的最底层是数组来实现的，数组里的元素可能为null，也有可能是单个对象，还有可能是单向链表或是红黑树。

