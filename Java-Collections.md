ArrayList -> Object []

oldCapacity + (oldCapacity >> 1)，相当于扩容1.5倍

底层数组存/取元素效率非常的高(get/set)，时间复杂度是O(1)，而查找，插入和删除元素效率似乎不太高，时间复杂度为O(n)

String -> char []

Time complexity O(n), O(1),
