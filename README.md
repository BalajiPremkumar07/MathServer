# Ex.03 Design a Website for Server Side Processing
## Date: 23-11-26

## AIM:
To create a web page to calculate Churn Rate using server-side scripts.

## FORMULA:
Churn Rate = (CustLost / InitCust) * 100
<br> InitCust --> Initial Customers Count
<br> CustLost --> Customers Lost Count

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Create a HTML file to implement form based input and output.

### Step 5:
Create python programs for views and urls to perform server side processing.

### Step 6:
Receive input values from the form using request.POST.get().

### Step 7:
Calculate the Result using the given formula.

### Step 8:
Display the calculated result in the server console.

### Step 9:
Render the result to the HTML template.

### Step 10:
Publish the website in Localhost.

## PROGRAM:
```
<html>
    <head>
    <title>
        churnrate
    </title>
    </head>
    <body>
        <h1>BALAJI (26007368)</h1>
        <h2> 
            Churn Rate
        </h2>
        <form method="POST">
            <label>
                initialcust
             </label>
            <input type="number" name="initial custOMER" value="{{i}}">
            <br>
            <label>
                customerlost:
            </label>
            <input type="number" name="customers Lost" value="{{c}}">
            <br>
            <input type="submit" value="calculate">
            <br>
            <label>
                  churnrate:
            </label>
            <input type="number" name="churnrate" value="{{churnrate}}">


        </form>
        
    </body>
</html>
```


## OUTPUT - SERVER SIDE:

<img width="1338" height="258" alt="image" src="https://github.com/user-attachments/assets/16b2e32c-1285-4a45-b052-0ea64d1e178e" />



## OUTPUT - WEBPAGE:

<img width="1523" height="773" alt="image" src="https://github.com/user-attachments/assets/87d86b1e-54c9-48d7-9e14-c2887628ce6c" />


## RESULT:
The the web page to calculate Churn Rate using server-side scripts is created successfully.
