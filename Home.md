Problems:

**1. Find median of a running array:** 

* Maintain 2 heaps (high & low),
  high = normal heap (MaxHeap), low = reverse order (Min Heap)
* Add number to queue that has less elements and then balance.
  (balance -> while(low > high){ take element from high and add it to low; take element from low and add it to high} )
* If both heaps are of same size, then median is average of them.
  If heaps are not equal, then low has median (since low gets insertion first in add())

***
