# Ex08 CAMU Schedule using Bootstrap
## Date:09-12-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```

<html>
<head>
    <title>Slot Time Table</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>
<center>
    <h3>SLOT TIME TABLE - THILACK R (26003316)</h3>
    <table class="table table-bordered">
        <tr class="bg-primary">
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>
        <tr class="bg-dark">
            <th>8-9.30</th>
            <td align="center">FWAD</td>
            <td align="center">PYTH</td>
            <td align="center">PYTH</td>
            <td align="center">FREE SLOT</td>
            <td align="center">MATHS</td>
            <td align="center">MATHS</td>
        </tr>
        <tr class="bg-warning">
            <th>9.45-11.15</th>
            <td align="center">FREE SLOT</td>
            <td align="center">FWAD</td>
            <td align="center">FREE SLOT</td>
            <td align="center">SNM</td>
            <td align="center">FWAD</td>
            <td align="center">DE</td>
        </tr>
        <tr class="bg-info">
            <th>11.15-1.15</th>
            <td colspan="6" align="center">L U N C H</td>
        </tr>
        <tr class="bg-light">
            <th>1.15-2.45</th>
            <td align="center">FWAD</td>
            <td align="center">FREE SLOT</td>
            <td align="center">FREE SLOT</td>
            <td align="center">MATHS</td>
            <td align="center">JAP</td>
            <td align="center">SNM</td>
        </tr>
        <tr class="bg-success">
            <th>3-4.30</th>
            <td align="center">EDM</td>
            <td align="center">FREE SLOT</td>
            <td align="center">CDS</td>
            <td colspan="3" align="center">FREE SLOT</td>
        </tr>
    </table>
    <br><br>
    <table border="1" cellspacing="2" cellpadding="8">
        <tr>
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>
        <tr>
            <td align="center">1.</td>
            <td align="center">19AI414</td>
            <td>Fundamentals of Web Application Development (FWAD)</td>
        </tr>
        <tr>
            <td align="center">2.</td>
            <td align="center">19AI301</td>
            <td>Python programming(PYTH)</td>
        </tr>
        <tr>
            <td align="center">3.</td>
            <td align="center">19MA220</td>
            <td>Maths for Artificial Intelligence(MATHS)</td>
        </tr>
        <tr>
            <td align="center">4.</td>
            <td align="center">19AI302</td>
            <td>Engineering Design and Modelling(EDM)</td>
        </tr>
        <tr>
            <td align="center">5.</td>
            <td align="center">19EE404</td>
            <td>Digital Electronics(DE)</td>
        </tr>
        <tr>
            <td align="center">6.</td>
            <td align="center">19EY708</td>
            <td>Career Development Skills (CDS)</td>
        </tr>
        <tr>
            <td align="center">7.</td>
            <td align="center">19MA211</td>
            <td>Statistics and Numerical Methods(SNM)</td>
        </tr>
        <tr>
            <td align="center">8.</td>
            <td align="center">19GE624</td>
            <td>Japanese Language(JAP)</td>
        </tr>   
    </table>
</center>
</body>
</html>

```

## OUTPUT:

![alt text](<calc/calcapp/static/Screenshot 2026-12-09 185737.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
