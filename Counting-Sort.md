# Counting Sort
Counting Sort is Alternative Sorting Algorithm, not like Quick Sort which is Comparison Sorting Algorithm.
This will make the Sorting process in Linear Time at the expense of Space. Counting Sort can sort lists where the elements have a small number of possible values, such as integers within a certain range.

This Video [here](https://www.youtube.com/watch?v=7zuGmKfUt7s&feature=youtu.be) illustrate the Counting Sort quickly.

## Steps
1. Counting.
2. Summation.
3. Subtraction and Indexing.

### Counting
In this Step we Count the number of occurrence for each element in the input list
for example
`var list = [9,4,15,7,1,1,7,2,10,9,0,1]`
number of occurrence for element 1 is => 3

we can make this by declaring list named Counting Sort starting from 0 to max element of the input and initiate all the values on it with Zeros at first like this
`var countingList = [Int](count: Int(max + 1), repeatedValue: 0)`

So the Counting Step will be like this:

    var countArray = [Int](count: Int(max + 1), repeatedValue: 0)

    for num in inputList{
        countArray[num] += 1
    }


### Summation
In this Step we Simply Sum the Count array from 0 to max element like this

    for i in 1..<countingList.count{
    countingList[i] += countingList[i-1]
    }

### Subtraction and Indexing.
In this Step we create new clear Result list with count to the same count of the input List, then we loop on each element in the input list and subtract one from it's corresponding count in Counting list then index with the result in Result list, like this  

    var sortedList = [Int] (count: Int(list.count), repeatedValue: 0)
    for num in list{
        countingList[num] -= 1
        sortedList[countingList[num]] = num
    }

This is it :)

## Analysis
Because the algorithm uses only simple for loops, without recursion or subroutine calls, it is straightforward to analyze. The initialization of the count array, and the second for loop which performs a prefix sum on the count array, each iterate at most k + 1 times and therefore take O(k) time. The other two for loops, and the initialization of the output array, each take O(n) time. Therefore, the time for the whole algorithm is the sum of the times for these steps, O(n + k)

This is (N)

        for num in list{
            countingList[num] -= 1
            sortedList[countingList[num]] = num
        }

and this is (K)

        for i in 1..<countingList.count{
            countingList[i] += countingList[i-1]
        }
So the total number of operations will be (n + k)

O(n + k)