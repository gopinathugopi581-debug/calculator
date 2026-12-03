# Ex.No:06 JavaScript Calculator
## Date:03-12-2026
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
<head>
    <style>
        .calc
        {
            text-align: center;
            align-items: center;
            border: 5px solid;
            width: 270px;
            background-color: rgb(27, 27, 27);
            border-radius: 5px;
            height: 750pxpx;
        }
        .row
        {
            border: 50px;
            align-items: center;
            margin: 5px;
            padding: 0px;
        }
        
        input[type="button"]{
            font-size: 20px;
            margin: 3px;
            height: 40px;
            width: 40px;
            background-color: rgb(72, 79, 79);
            color: aliceblue;
            border-radius: 5px;
        }
        h1{
            background-color: rgb(98, 96, 121);
            border: 5px solid rgb(0, 24, 45);
            color: rgb(240, 120, 144);
        }
        input[type="text"]{
            text-align: right;
            background-color: rgb(107, 137, 162);
            font-size: 15px;
            block-size: 30px;
        }
        
    </style>
</head>
<body style="padding-left: 250px; background-color: rgb(66, 67, 68);">
    <div class="calc">
        <h1 style="font-size: 30px;"><b>Simple calculator</b></h1>
        <input type="text" style="border: 5px solid rgb(74, 74, 74); border-radius: 6px; font-size: 25; width: 225px; height: 40px;" id="cal">
        <div class="row">
            <input type="button" value="1" onclick="cal.value+='1'">
            <input type="button" value="2" onclick="cal.value+='2'">
            <input type="button" value="3" onclick="cal.value+='3'">
            <input type="button" value="+" style="background-color: rgb(230, 140, 70);" onclick="cal.value+='+'">
        </div>
        <div class="row">
            <input type="button" value="4" onclick="cal.value+='4'">
            <input type="button" value="5" onclick="cal.value+='5'">
            <input type="button" value="6" onclick="cal.value+='6'">
            <input type="button" value="-" style="background-color: rgb(230, 140, 70);" onclick="cal.value+='-'">
        </div>
        <div class="row">
            <input type="button" value="7" onclick="cal.value+='7'">
            <input type="button" value="8" onclick="cal.value+='8'">
            <input type="button" value="9" onclick="cal.value+='9'">
            <input type="button" value="*" style="background-color: rgb(230, 140, 70);" onclick="cal.value+='*'">
        </div>
        <div class="row">
            <input type="button" value="C" style="background-color: brown;" onclick="cal.value=' '">
            <input type="button" value="0" onclick="cal.value+='0'">
            <input type="button" value="=" style="background-color: rgb(80, 174, 84);" onclick="cal.value=(eval(cal.value))">
            <input type="button" value="/" style="background-color: rgb(230, 140, 70);" onclick="cal.value+='/'">
        </div>
        <br>
    </div>
</body>
```


## OUTPUT
<img width="1316" height="988" alt="image" src="https://github.com/user-attachments/assets/d6658f76-7e90-47d6-ba83-5e5560eb201e" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

