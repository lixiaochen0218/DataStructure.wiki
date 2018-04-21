ArrayList -> Object [ ]

LinkedList -> Node 链表

线性表

* 顺序组 ArrayList 

* 链表 
1. 循环链表 
2. 双向链表表 
3. 双向链表 LinkedList 

oldCapacity + (oldCapacity >> 1)，相当于扩容1.5倍

Time complexity O(n), O(1),

底层数组存/取元素效率非常的高(get/set)，时间复杂度是O(1)，而查找，插入和删除元素效率似乎不太高，时间复杂度为O(n)

String -> char []

ArrayList VS Vector

1、Vector是线程安全的，ArrayList不是线程安全的。With synchronized keyword in manipulation method.

2、ArrayList在底层数组不够用时在原来的基础上扩展0.5倍，Vector是扩展1倍。

和ArrayList和Vector一样，同样的类似关系的类还有HashMap和HashTable，StringBuilder和StringBuffer，后者是前者线程安全版本的实现
