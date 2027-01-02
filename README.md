# DSA_in_Java
Documenting my step-by-step journey of learning Data Structures and Algorithms in Java—from core fundamentals to problem-solving.

# 1D Array Practice (Java)

Practice solutions for foundational 1D array problems in Java.

## Problems Included
- **Sum of Elements (`SumOfElements.java`):** Calculates the total sum of elements in an integer array.
- **Linear Search (`LinearSearch.java`):** Searches sequentially for a target element in the array.
- **Maximum Element (`MaximumElement.java`):** Finds the largest element in the array.
- **Minimum Element (`MinimumElement.java`):** Finds the smallest element in the array.
- **Reverse an Array (`ReverseArray.java`):** Reverses the array in-place using the two-pointer approach.

- 
# 2D Array Practice (Java)

Foundational practice solutions for 2D arrays, matrices, and jagged arrays in Java.

## Problems Included
- **Taking Input (`InputTaking.java`):** Reads a `3x4` matrix using `Scanner` and prints it in matrix form.
- **Maximum Element (`MaxElement.java`):** Finds the largest value across all rows and columns of a 2D array.
- **Row-Wise Sum (`RowWiseSum.java`):** Computes and prints the sum of elements for each row.
- **Column-Wise Sum (`ColWiseSum.java`):** Computes and prints the sum of elements for each column.
- **Sum of Diagonal Elements (`SumOfDiagonal.java`):** Calculates the sum of the primary diagonal (`arr[i][i]`) of a square matrix.
- **Transpose of Matrix (`Transpose.java`):** Prints the row-column transposed view of a given matrix.
- **Jagged / Ragged Array (`JaggedArray.java`):** Creates a 2D array with variable column lengths per row, populates values, and prints them.

- # String Practice (Java)

Foundational practice solutions for String creation, built-in methods, traversal, and character manipulation in Java.

## Problems Included
- **Basics of String (`BasicOfString.java`):** Demonstrates string creation (`String` literal vs `new String()`), built-in methods (`charAt`, `length`, `substring`, `contains`, `replace`, `split`, `valueOf`), comparison methods (`==`, `equals`, `equalsIgnoreCase`), and taking user input via `Scanner`.
- **Print Characters (`PrintCharacters.java`):** Traverses a string and prints each character separated by a space.
- **Count Characters (`CountLength.java`):** Iterates through a string to count and return the total number of characters.
- **Count Vowels (`CountVowels.java`):** Counts the total number of vowels (`a, e, i, o, u`) present in a lowercase string.
- **Reverse String (`ReverseString.java`):** Prints a string in reverse order without using built-in reverse methods.
- **Palindrome Check (`Palindrome.java`):** Reverses a string and checks whether it matches the original string.
- **Count Consonants (`CountConsonants.java`):** Counts non-vowel, non-space characters in a string.
- **Uppercase Conversion (`UpperCaseConversion.java`):** Converts lowercase characters to uppercase using ASCII value manipulation (`ch - 32`) without `toUpperCase()`.
- **Frequency of Character (`FrequencyOfCharacter.java`):** Counts how many times a specific target character appears in a string.
- **Remove Spaces (`RemoveSpace.java`):** Constructs a new string by skipping all whitespace characters.
- **Only Digit Check (`OnlyDigitCheck.java`):** Verifies whether every character in a non-empty string is a numeric digit using `Character.isDigit()`.
- **Count Alphabetic Characters (`CountWords.java`):** Counts all alphabetic characters in a string using `Character.isAlphabetic()`.

# Number Practice (Java)
Foundational practice solutions for digit manipulation, number properties, primes, GCD, and LCM in Java.

## Problems Included
- **Print Digits of a Number (DigitPrintOfNumber.java):** Extracts and prints each digit of a number in reverse order using the modulo (%) and division (/) operators.

- **Count Number of Digits (CountDigitOfNumber.java):** Iterates through a number by repeatedly dividing by 10 to count and return the total number of digits.

- **Sum of Digits (SumOfDigits.java):** Extracts each digit of a given number and calculates their cumulative sum.

-**Reverse a Number (ReverseANumber.java):** Reconstructs a number in reverse order by shifting digits left (rev * 10 + digit).

- **Palindrome Check (Palindrome.java):** Reverses a given number and compares it with the original value to determine if it is a palindrome.

- **Prime Check (PrimeCheck.java):** Checks whether a given number is prime by testing divisibility.

- **GCD of Two Numbers (GCD.java):** Finds the Greatest Common Divisor (GCD) of two integers using the Euclidean algorithm.

- **LCM of Two Numbers (LCM.java):** Computes the Least Common Multiple (LCM) of two numbers using the relationship LCM * GCD = a * b.

- **Armstrong Number (ArmstrongNumber.java):** Counts the digits of a number and checks whether the sum of each digit raised to the power of the total digit count equals the original number.

- **Perfect Number (PerfectNumber.java):** Finds the proper divisors of a number up to its square root and checks if their sum equals the number itself.

- **Primes in Range (PrimeInRange.java):** Checks each number from 1 up to a given limit n and prints all prime numbers found.

- **Binary to Decimal (BinarytoDecimal.java)**: Takes a binary number as input from the user and converts it into its equivalent decimal number.

- **Decimal to Binary (DecimalToBinary.java)**: Takes a decimal number as input from the user and converts it into its equivalent binary number.

# Collection Framework Practice (Java)

- Foundational practice solutions exploring the Java Collections Framework, interfaces, and dynamic data structures.

##Problems Included

**Basics of ArrayList (ArraylistMain.java)**: Demonstrates the hierarchy (Collection interface → List sub-interface → ArrayList class), object creation, traversal (Iterator and enhanced for loop), sorting (Collections.sort() in ascending and descending order), and core built-in methods (add, remove, addAll, removeAll, size, clear, get, set, toArray, contains, clone, isEmpty, indexOf, and ensureCapacity).

**Basics of LinkedList (List/LinkedListMain.java)**: Demonstrates creating a LinkedList and exploring its built-in methods for both ends and queue-like operations (add, addFirst, addLast, getFirst, getLast, removeFirst, removeLast, peek, poll, and offer).

**Basics of Stack (List/StackMain.java)**: Demonstrates the LIFO Stack class and its core built-in methods: push() (adds elements), pop() (removes the top element), peek() (returns the top element), search() (returns the 1-based position of an element from the top), and empty() (checks if the stack is empty).
