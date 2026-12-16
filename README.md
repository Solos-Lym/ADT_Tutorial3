
	Name: Solos Lymkhanakhom 
	Student ID: 690755911
	Assignment: Tutorial 2 Abstract Data
	“I wrote this code myself and did not use generative AI to produce any part of it.”

# 📄 Assignment: Tutorial 3 
This assignment named #Tutorial3 in subject "SE9541102 Abstract Data and Problem Solving"

This assignment reviews 
- Basic Sort (Bubble Sort, Selection Sort, Insertion Sort)
- Advance Sort (Merge Sort)

The program Tutorial 2 aims to 
-  Sort an array with different approach of sorting
## 🖥️ How to compile the source code 
### 🗂️ Tutorial2 Folder
The assignment is in a folder named "Tutorial 3" which contain multiple files are
- [ ] #SourceCode:  Tutorial3.java 
- [ ] #Readme : README.Tutorial3.md  

If you want to change `array` to sort. You must change `int[] data` in the source code file *Tutorial3.java*.
### 📝 Compile source code
To compile a source code using these program to compile the code by using following code. 
	⭐️ Windows: PowerShell 
	⭐️ MacOS: Terminal 

``` bash
# To compile java source code in Terminal 

javac Tutorial3.java

```

## 🖥️ How to run the source code 
After compile the source code, you can run the compiled code. Following code is an example to run an array. 

``` bash
# To run java code in Terminal 

java Tutorial3

```


## 📝 Example of output 

``` bash
# 📝 Example of output: 

Start:  [3, 4, 7, 11, 15, 19]

=== Bubble sort ===
Pass 1: [3, 4, 7, 11, 15, 19]
No swaps in this pass, so the array is sorted. Stop.

=== Selection sort ===
i = 0, min = 3: [3, 4, 7, 11, 15, 19]
i = 1, min = 4: [3, 4, 7, 11, 15, 19]
i = 2, min = 7: [3, 4, 7, 11, 15, 19]
i = 3, min = 11: [3, 4, 7, 11, 15, 19]
i = 4, min = 15: [3, 4, 7, 11, 15, 19]

=== Insertion sort ===
i = 1, key = 4: [3, 4, 7, 11, 15, 19]
i = 2, key = 7: [3, 4, 7, 11, 15, 19]
i = 3, key = 11: [3, 4, 7, 11, 15, 19]
i = 4, key = 15: [3, 4, 7, 11, 15, 19]
i = 5, key = 19: [3, 4, 7, 11, 15, 19]

=== Merge sort ===
merge [3] + [4] -> [3, 4]
merge [3, 4] + [7] -> [3, 4, 7]
merge [11] + [15] -> [11, 15]
merge [11, 15] + [19] -> [11, 15, 19]
merge [3, 4, 7] + [11, 15, 19] -> [3, 4, 7, 11, 15, 19]
Result: [3, 4, 7, 11, 15, 19]
[Finished in 2.0s]
```

#### Contact 
#E-mail : 690755911@cmu.ac.th 
