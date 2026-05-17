# 🔎 First Element Finder

A simple JavaScript function that searches through an array and returns the **first element** that passes a given test function (truth test).

If no element passes the test, the function returns `undefined`.

---

# 📌 Project Objective

Create a function named `findElement` that:

* Accepts an array and a test function as arguments
* Loops through the array
* Checks each element using the test function
* Returns the first element that passes the test
* Returns `undefined` if no match is found

---

# 💻 Code Implementation

```javascript id="fxi7sm"
function findElement(arr, func) {
  for (let i = 0; i < arr.length; i++) {
    if (func(arr[i])) {
      return arr[i];
    }
  }

  return undefined;
}
```

---

# 🧠 How It Works

The function uses:

* A `for` loop to go through the array
* A callback function (`func`) to test each element
* An `if` statement to check whether the test returns `true`

---

# 🔍 Step-by-Step Explanation

## 1. Function Declaration

```javascript id="9yb3o1"
function findElement(arr, func)
```

### Parameters

| Parameter | Description                              |
| --------- | ---------------------------------------- |
| `arr`     | The array to search through              |
| `func`    | The test function used to check elements |

---

# 2. Loop Through the Array

```javascript id="l10s58"
for (let i = 0; i < arr.length; i++)
```

This loop checks every element one by one.

---

# 3. Run the Truth Test

```javascript id="6jn7uk"
if (func(arr[i]))
```

The current array item is passed into the test function.

If the function returns `true`, the element passes the test.

---

# 4. Return the First Matching Element

```javascript id="8w7lh9"
return arr[i];
```

As soon as a matching element is found, the function stops and returns it.

---

# 5. Return Undefined if Nothing Matches

```javascript id="ggxsl1"
return undefined;
```

If the loop finishes without finding a match, the function returns `undefined`.

---

# 🧪 Example Usage

## Example 1: Find the First Even Number

```javascript id="mmy9u2"
findElement([1, 3, 5, 8], function(num) {
  return num % 2 === 0;
});
```

### Output

```javascript id="3p0qqp"
8
```

---

# 🧮 Why `% 2 === 0` Means Even

The modulus operator `%` gives the remainder after division.

Example:

```javascript id="xnh5h7"
8 % 2
```

Result:

```javascript id="gw1bnf"
0
```

Since the remainder is `0`, the number is even.

---

# Example 2: No Matching Element

```javascript id="y7r79f"
findElement([1, 3, 5], function(num) {
  return num % 2 === 0;
});
```

### Output

```javascript id="ag89u8"
undefined
```

---

# Example 3: Find a String Longer Than 5 Characters

```javascript id="zdjnmh"
findElement(["hello", "world", "javascript"], function(str) {
  return str.length > 5;
});
```

### Output

```javascript id="kzzlg7"
"javascript"
```

---

# 📚 Concepts Learned

This project helps you understand:

* JavaScript functions
* Callback functions
* Arrays and loops
* Conditional statements
* Truth tests
* Returning values from functions

---

# 🚀 Features

* Works with numbers and strings
* Flexible reusable logic
* Supports custom test conditions
* Beginner-friendly implementation

---

# 🎯 Key Idea

The `findElement` function itself does not know what kind of test is being performed.

It simply:

1. Takes a test function
2. Runs it on each element
3. Returns the first element where the test returns `true`

This makes the function reusable for many different conditions.

---

# 🔥 Possible Improvements

You can also solve this using JavaScript’s built-in `.find()` method:

```javascript id="dzhbca"
function findElement(arr, func) {
  return arr.find(func);
}
```

---

# 📂 Project Structure

```plaintext id="06tl64"
first-element-finder/
│
├── index.js
└── README.md
```

---

# 📜 License

This project is free to use for learning and practice purposes.
