## Unit Test Plan

## 1.sum(a, b)

This will be a function that takes two Numbers as arguments, a and b, and returns their sum (ie: a + b).
Solution: We could therefore describe our function using the following three test cases:

### Describe sum:

- it should return 8 when adding 4 and 4
- it should return 0 when adding 6 and -6
- it should return 20.1 when adding 19 and 1.1


## 2.product(a,b)

This will be a function that takes two Numbers as arguments, a and b, and returns their product (ie: a x b).
Solution: We could therefore describe our function using the following three test cases:
 
### Describe product:

- it should return 10 when multiplying 2 and 5
- it should return 0 when multiplying 0 and 3
- it should return 1000 when multiplying 100 and 10

## 3.min(a, b)

This will be a function that takes two Numbers as arguments, a and b, and returns the smallest of the two. If the two numbers are equal, then the first is returned.
Solution: We could therefore describe our function using the following three test cases:
 
### Describe min:

- it should return first number 5 when both numbers are same as 5 and 5
- it should return 4 when one is 6 and other is 4
- it should return -2 when one is 10 and other is -2

## 4.max(a, b)

This will be a function that takes two Numbers as arguments, a and b, and returns the largest of the two. If the two numbers are equal, then the first is returned.
Solution: We could therefore describe our function using the following three test cases:

 
### Describe max:

- it should return first number 8 when both the numbers are same as 8 and 8
- it should return 10 when one number is 9 and other is 10
- it should return 7 when one number is 7 and other is -5

## 5.head(arr)

This will be a function that takes a single Array as its argument, and returns the head of the array, that is, the first value in the array. This can be an array of any kind (Numbers, Strings, Arrays, etc). If the array is empty, then the function should return null.

Solution: We could therefore describe our function using the following three test cases:

  ### Describe head(arr):

- it should return Null if the array is empty
- it should return 6 if the array is [6,7,8]
- it should return 'how are you' if the array is ['how are you']

## 6.tail(arr)

This will be a function that takes a single Array as its argument, and returns the tail of the array, that is, the last value in the array. This can be an array of any kind (Numbers, Strings, Arrays, etc). If the Array is empty, then the function should return null.
Solution: We could therefore describe our function using the following three test cases:

### Describe tail(arr):

- it should return Null if the array is empty
- it should return 8 if the array is [6,7,8]
- it should return 'I am good' if the array is ['I am good']

## 7.mid(arr)

This will be a function that takes a single Array as its argument, and does one of two things.
If the array has an odd number of elements, it returns the middle element of the array. For example, if the array is [3, 6, 8], it returns 6.
If the array has an even number of elements, it returns a new array with the two middle elements of the original array. For example, if the array is [“john”, “paul”, “george”, “ringo”], it returns [“paul”, “george”].

Note that the provided array can be of any kind (Numbers, Strings, Arrays, etc.). If the array is empty, then the function should return null.
Solution: We could therefore describe our function using the following three test cases:

   ### Describe mid(arr):

- it should return Null if the array is empty
- it should return 2 if the array is [4,2,8]
- it should return ["smith","brown"] if the array is  ["john","smith","brown","victoria"] 

## 8.total(arr)

This will be a function that takes a single Array of Numbers as an argument, and returns the sum of adding up all elements in the array. For example, if the array is [2, 4, 6], then the function should return 12. If the array is empty, then the function should return 0.
Solution: We could therefore describe our function using the following three test cases:

 ### Describe total(arr):

- it should return 30 if the array is [4,8,18]
- it should return 0 if the array is empty
- it should return 25 if the array is [5,-5,25]


## 9.average(arr)

This will be a function that takes a single Array of Numbers as an argument, and returns the average value of all elements in the array. For example, if the array is [2, 5, 11], then the function should return 3. If the array is empty, then the function should return null.
Solution: We could therefore describe our function using the following three test cases:

### Describe average(arr):

- it should return 7.3 if the array is [8,5,9]
- it should return Null if the array is empty
- it should return 3 if the array is [8,0,-3,7]

## 10.smallest(arr)

This will be a function that takes a single Array of Numbers as an argument, and returns the smallest value of all elements in the array. For example, if the array is [2, 5, 11], then the function should return 2. If the array is empty, then the function should return null.
Solution: We could therefore describe our function using the following three test cases:

### Describe smallest(arr):

- it should return Null if the array is empty
- it should return 10 if the array is [20,10,50]
- it should return -5 if the array is [-5,0,8]


## 11.largest(arr)

This will be a function that takes a single Array of Numbers as an argument, and returns the largest value of all elements in the array. For example, if the array is [2, 5, 11], then the function should return 11. If the array is empty, then the function should return null.
Solution: We could therefore describe our function using the following three test cases:

### Describe largest(arr):


- it should return Null if the array is empty
- it should return 50 if the array is [10,50,20]
- it should return 8 if the array is [-5,0,8]



## 12.merge(arr1, arr2)

This will be a function that takes two Arrays of Numbers as arguments, arr1 and arr2, and returns a new array containing the elements of arr1 and arr2 in alternating order. For example, if arr1 is [4, 7] and arr2 is [-9, 0], then the return value should be [4, -9, 7, 0]. If one of the arrays is empty, the function should return the other array. If both arrays are empty, the function should return null.
Solution: We could therefore describe our function using the following three test cases:

### Describe merge(arr1, arr2):


- it should return Null if both arrays are empty
- it should return [1,-3,0,9] if the arr1 is [1,0] and arr2 is [-3,9]
- it should return [5,9] if the arr1 is [] and arr2 is [5,9]



