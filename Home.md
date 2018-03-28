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


idea - 
BZ9WJXEPWF-eyJsaWNlbnNlSWQiOiJCWjlXSlhFUFdGIiwibGljZW5zZWVOYW1lIjoiSlBNb3JnYW4gQ2hhc2UiLCJhc3NpZ25lZU5hbWUiOiJSYXZhbCBDaGlubWF5IE4iLCJhc3NpZ25lZUVtYWlsIjoiY2hpbm1heS5uLnJhdmFsQGpwbWNoYXNlLmNvbSIsImxpY2Vuc2VSZXN0cmljdGlvbiI6IiIsImNoZWNrQ29uY3VycmVudFVzZSI6dHJ1ZSwicHJvZHVjdHMiOlt7ImNvZGUiOiJJSSIsImZhbGxiYWNrRGF0ZSI6IjIwMTctMDktMTEiLCJwYWlkVXBUbyI6IjIwMTgtMDktMTAifV0sImhhc2giOiI2NjY0NjcxLzQzODAwMjMiLCJncmFjZVBlcmlvZERheXMiOjcsImF1dG9Qcm9sb25nYXRlZCI6ZmFsc2UsImlzQXV0b1Byb2xvbmdhdGVkIjpmYWxzZX0=-hR9RbY2LKG9u5tk54T0k+4DxLAtRA0+f+HLVVi0huPfO4mJsks4uj8yzmpa4caJtp9BOHLRDdlcDh4nwtNCl6M7QfHT5x/SC4ag0Y+NssjKtVMq6AgapZ3nDoS2wvTVxeXQWUAqCkDOfbQFq0RaTprOft11hWFAZidOT9I0KMX+fIqpEclyu/brKxSnl9NNy4VcGdLZK7YX76ugOG3OdOY5BlqN5ZwjP86OzZWKUo3c7jF50b0DbxDE0cKBXp6WnXWVwn+DWKq2u4FwORHGWFBQD0Gdyprwzg+9crYbWy7njgzFu2P5NPb29R9cNFXao1TlICs2MTagU1vXsciXVJA==-MIIEPjCCAiagAwIBAgIBBTANBgkqhkiG9w0BAQsFADAYMRYwFAYDVQQDDA1KZXRQcm9maWxlIENBMB4XDTE1MTEwMjA4MjE0OFoXDTE4MTEwMTA4MjE0OFowETEPMA0GA1UEAwwGcHJvZDN5MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAxcQkq+zdxlR2mmRYBPzGbUNdMN6OaXiXzxIWtMEkrJMO/5oUfQJbLLuMSMK0QHFmaI37WShyxZcfRCidwXjot4zmNBKnlyHodDij/78TmVqFl8nOeD5+07B8VEaIu7c3E1N+e1doC6wht4I4+IEmtsPAdoaj5WCQVQbrI8KeT8M9VcBIWX7fD0fhexfg3ZRt0xqwMcXGNp3DdJHiO0rCdU+Itv7EmtnSVq9jBG1usMSFvMowR25mju2JcPFp1+I4ZI+FqgR8gyG8oiNDyNEoAbsR3lOpI7grUYSvkB/xVy/VoklPCK2h0f0GJxFjnye8NT1PAywoyl7RmiAVRE/EKwIDAQABo4GZMIGWMAkGA1UdEwQCMAAwHQYDVR0OBBYEFGEpG9oZGcfLMGNBkY7SgHiMGgTcMEgGA1UdIwRBMD+AFKOetkhnQhI2Qb1t4Lm0oFKLl/GzoRykGjAYMRYwFAYDVQQDDA1KZXRQcm9maWxlIENBggkA0myxg7KDeeEwEwYDVR0lBAwwCgYIKwYBBQUHAwEwCwYDVR0PBAQDAgWgMA0GCSqGSIb3DQEBCwUAA4ICAQC9WZuYgQedSuOc5TOUSrRigMw4/+wuC5EtZBfvdl4HT/8vzMW/oUlIP4YCvA0XKyBaCJ2iX+ZCDKoPfiYXiaSiH+HxAPV6J79vvouxKrWg2XV6ShFtPLP+0gPdGq3x9R3+kJbmAm8w+FOdlWqAfJrLvpzMGNeDU14YGXiZ9bVzmIQbwrBA+c/F4tlK/DV07dsNExihqFoibnqDiVNTGombaU2dDup2gwKdL81ua8EIcGNExHe82kjF4zwfadHk3bQVvbfdAwxcDy4xBjs3L4raPLU3yenSzr/OEur1+jfOxnQSmEcMXKXgrAQ9U55gwjcOFKrgOxEdek/Sk1VfOjvS+nuM4eyEruFMfaZHzoQiuw4IqgGc45ohFH0UUyjYcuFxxDSU9lMCv8qdHKm+wnPRb0l9l5vXsCBDuhAGYD6ss+Ga+aDY6f/qXZuUCEUOH3QUNbbCUlviSz6+GiRnt1kA9N2Qachl+2yBfaqUqr8h7Z2gsx5LcIf5kYNsqJ0GavXTVyWh7PYiKX4bs354ZQLUwwa/cG++2+wNWP+HtBhVxMRNTdVhSm38AknZlD+PTAsWGu9GyLmhti2EnVwGybSD2Dxmhxk3IPCkhKAK+pl0eWYGZWG3tJ9mZ7SowcXLWDFAk0lRJnKGFMTggrWjV8GYpw5bq23VmIqqDLgkNzuoog==