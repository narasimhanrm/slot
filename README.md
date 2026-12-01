# Ex04 Time Table
## Date: 01-12-2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```

<html>
<head>
    <title>Slot Time Table</title>
</head>

<body>

    <img src="/static/logo.png" alt="College Logo" width="400" height="100">
    <h1>SAVEETHA ENGINEERING COLLEGE</h1>
    <h2>SLOT TIME TABLE - NARASIMHAN RM (26019371)</h2>

    <table border="1" cellpadding="5">

        <tr>
            <th>TIMINGS</th>
            <th>MONDAY</th>
            <th>TUESDAY</th>
            <th>WEDNESDAY</th>
            <th>THURSDAY</th>
            <th>FRIDAY</th>
            <th>SATURDAY</th>
        </tr>

        <tr>
            <th>8:00 AM - 9:29 AM</th>
            <td>COMENG</td>
            <td>SCOFT-MM</td>
            <td>PYT</td>
            <td>SCOFT-MM</td>
            <td>CA</td>
            <td>EMPD</td>
        </tr>

        <tr>
            <th>9:45 AM - 11:15 AM</th>
            <td>PYT</td>
            <td>EMPD</td>
            <td>FREE SLOT</td>
            <td>BEEE</td>
            <td>FREE SLOT</td>
            <td>FWAD</td>
        </tr>

        <tr>
            <th>11:30 AM - 12:15 PM</th>
            <td>PYT</td>
            <td>CDS</td>
            <td>COMENG</td>
            <td>PYT</td>
            <td>SCOFT-MM</td>
            <td>FREE SLOT</td>
        </tr>

        <tr>
            <th>12:15 PM - 12:59 PM</th>
            <td>FREE SLOT</td>
            <td>EMPD</td>
            <td>CA</td>
            <td>FREE SLOT</td>
            <td>PYT</td>
            <td>COMENG</td>
        </tr>

        <tr>
            <th>1:15 PM - 2:45 PM</th>
            <td>BEEE</td>
            <td>PYT</td>
            <td>COMENG</td>
            <td>CDS</td>
            <td>FWAD</td>
            <td>FWAD</td>
        </tr>

        <tr>
            <th>3:00 PM - 4:30 PM</th>
            <td>CA</td>
            <td>FREE SLOT</td>
            <td>EMPD</td>
            <td>SCOFT-MM</td>
            <td>FREE SLOT</td>
            <td>BEEE</td>
        </tr>

    </table>

    <h2>SUBJECT DETAILS</h2>

    <table border="1" cellpadding="5">

        <tr>
            <th>S.NO</th>
            <th>SUBJECT CODE</th>
            <th>SUBJECT NAME</th>
        </tr>

        <tr>
            <td>1</td>
            <td>19AI414</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT (FWAD)</td>
        </tr>

        <tr>
            <td>2</td>
            <td>19AI303</td>
            <td>ENGINEERING MECHANICS AND PRODUCT DEVELOPMENT(EMPD)</td>
        </tr>

        <tr>
            <td>3</td>
            <td>19AI301</td>
            <td>PYTHON PROGRAMMING (PYT)</td>
        </tr>

        <tr>
            <td>4</td>
            <td>19EE305</td>
            <td>BASIC ELECTRICAL, ELECTRONICS AND MEASUREMENT ENGINEERING(BEEE)</td>
        </tr>

        <tr>
            <td>5</td>
            <td>19CS305</td>
            <td>COMPUTER ARCHITECTURE(CA)</td>
        </tr>

        <tr>
            <td>6</td>
            <td>19EY708</td>
            <td>CAREER DEVELOPMENT SKILLS(CDS)</td>
        </tr>

        <tr>
            <td>7</td>
            <td>19EN101</td>
            <td>COMMUNICATIVE ENGLISH(COMENG)</td>
        </tr>

        <tr>
            <td>8</td>
            <td>19AI302</td>
            <td>SOFT COMPUTING AND MACHINE MODELLING(SCOFT-MM)</td>
        </tr>

    </table>

</body>
</html>
```


## OUTPUT

![alt text](<Screenshot (39).png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
