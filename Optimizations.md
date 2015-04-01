# Optimizations

These optimizations are being worked on in the opt-js branch.

**Apply to Vector**

#####1 - constructor

1. Stopping making new array and slicing arguments into it
2. Using `for` loop rather than `.forEach(fn)`

#####2 - add

1. Using for loop instead of map.
2. Caching values arrays.

#####3 - subtract

1. Using for loop instead of map.
2. Caching values arrays.

#####4 - scale

1. Using for loop instead of map.
2. Caching values arrays.

#####5 - zeros

1. Use for loop instead of Array.apply and .map

#####6 - ones

1. Use for loop instead of Array.apply and .map

#####7 - equals

1. Use fast loop to check equality. Douglas Crockford would not approve: https://www.youtube.com/watch?v=taaEzHI9xyY&t=50m42s

Fixes Bug 1

#####8 - min
1. For loop rather than .each(fn)
2. values caching

#####9 - max
1. For loop rather than .each(fn)
2. values caching

#####10 - max
1. For loop rather than .forEach(fn)
2. values caching

#####11 - max
1. Remove inner function call