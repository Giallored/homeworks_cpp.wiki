```
Author: Giallored
Branch: homework_3
Commit: 9bb60dc25766908a58f3944eb91cd71f16de4564
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 1 | Print hello world | Build binary | ✅ |
|  |  | Output is correct | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ❌ |
| Homework 3 | Guessing game | Build binary | ✅ |
|  |  | Guess 1 out of 1 numbers | ✅ |
|  |  | Guess after some searching | ✅ |

# Encountered errors

<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for you in spring</b></summary>


**`Status code`** 13

**`Input`**
```
echo You spring fearless clever | ./fortune_teller
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,8 +1,9 @@

 Welcome to the fortune teller program!
-Please enter your name: 
-Please enter the time of year when you were born:(pick from 'spring', 'summer', 'autumn', 'winter'): 
-Please enter an adjective: 
-Please enter another adjective: 
+Please enter your name:
+Please enter the time of year when you were born:
+(pick from 'spring', 'summer', 'autumn', 'winter')
+Please enter an adjective:
+Please enter another adjective:
 
 Here is your description:
 You, the clever STL guru that eats UB for breakfast

```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name: 
Please enter the time of year when you were born:(pick from 'spring', 'summer', 'autumn', 'winter'): 
Please enter an adjective: 
Please enter another adjective: 

Here is your description:
You, the clever STL guru that eats UB for breakfast

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
