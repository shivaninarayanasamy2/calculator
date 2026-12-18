# Ex.No:06 JavaScript Calculator
## Date: 18.12.2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.
## PROGRAM
```
<html>
    <style>
        body {
            font-family: Arial;
            background-color: lightblue;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .calculator {
            background-color: black;
            padding: 20px;
            border-radius: 15px;
            width: 280px;
        }

        #display {
            width: 95%;
            height: 50px;
            font-size: 25px;
            text-align: right;
            margin-bottom: 15px;
        }

        button {
            width: 55px;
            height: 50px;
            margin: 3px;
            font-size: 20px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }

        button:hover {
            background-color: lightgray;
        }

        .operator {
            background-color: orange;
        }

        .clear {
            background-color: red;
            color: white;
        }
    </style>
<body>

<div class="calculator">

    <input type="text" id="display" readonly>

    <br>

    <button class="clear" onclick="clearDisplay()">C</button>
    <button onclick="deleteLast()">DEL</button>
    <button class="operator" onclick="append('/')">÷</button>
    <button class="operator" onclick="append('*')">×</button>

    <br>

    <button onclick="append('7')">7</button>
    <button onclick="append('8')">8</button>
    <button onclick="append('9')">9</button>
    <button class="operator" onclick="append('-')">−</button>

    <br>

    <button onclick="append('4')">4</button>
    <button onclick="append('5')">5</button>
    <button onclick="append('6')">6</button>
    <button class="operator" onclick="append('+')">+</button>

    <br>

    <button onclick="append('1')">1</button>
    <button onclick="append('2')">2</button>
    <button onclick="append('3')">3</button>
    <button class="operator" onclick="calculate()">=</button>

    <br>

    <button onclick="append('0')">0</button>
    <button onclick="append('.')">.</button>

</div>

<script>
    let display = document.getElementById("display");

    function append(value) {
        display.value += value;
    }

    function clearDisplay() {
        display.value = "";
    }

    function deleteLast() {
        display.value = display.value.slice(0, -1);
    }

    function calculate() {
        try {
            if (display.value === "") return;

            let expression = display.value;

            if (!/^[0-9+\-*/.() ]+$/.test(expression)) {
                throw new Error();
            }

            let result = Function(
                '"use strict"; return (' + expression + ')'
            )();

            if (!Number.isFinite(result)) {
                throw new Error();
            }

            display.value = result;

        } catch {
            display.value = "Error";
        }
    }
</script>

</body>
</html>
```


## OUTPUT

<img width="1912" height="962" alt="image" src="https://github.com/user-attachments/assets/ba23f563-636a-439c-b385-1081d4d9e19c" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
