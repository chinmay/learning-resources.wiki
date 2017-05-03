Problems:

**Find median of a running array** 

* Maintain 2 heaps (high & low),
  high = normal heap (MaxHeap), low = reverse order (Min Heap)
* Add number to queue that has less elements and then balance.
  (balance -> while(low > high){ take element from high and add it to low; take element from low and add it to high} )
* If both heaps are of same size, then median is average of them.
  If heaps are not equal, then low has median (since low gets insertion first in add())

***
**TwoSum** 
 
Given an array of integers, return indices of the two numbers such that they add up to a specific target.
You may assume that each input would have exactly one solution, and you may not use the same element twice.
Given nums = [2, 7, 11, 15], target = 9, Because nums[0] + nums[1] = 2 + 7 = 9, return [0, 1]

Solution: Put values in HashMap and search for diff (target - num[i]). Optimize to do in single for loop.

***
**KSum**

Given an array of integers and an integer k, find the total number of continuous subarrays whose sum equals to k.

Input: [3,4,7,2,-3,1,4,2] & k = 7, Output: 4  {[3,4],[7],[7,2,-3,1],[1,4,2]}
```java
public int subArraySum(int[] nums, int target) {
		int count = 0, sum = 0;
		HashMap < Integer, Integer > map = new HashMap < > ();
		map.put(0, 1);
		for (int i = 0; i < nums.length; i++) {
			sum += nums[i];
			int diff = sum - target;
			if (map.containsKey( diff ))
				count += map.get( diff );
			if (map.containsKey(sum))
				map.put(sum, map.get(sum) + 1);
			else
				map.put(sum, 1);
		}
		return count;
	}
```