# Ex08 CAMU Schedule using Bootstrap
## Date:20-12-26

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
        <title>Sec Timetable</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        
<center>
     
    <h1>SAVEETHA ENGINEERING COLLEGE</h1>


    <h2>CLG TIME TABLE</h2> 
    <h1>RAKSHANA -A(26005835)</h1>
    <table class="table">
       <tr class="bg-warning">
         <th>Day/Time</th>
         <th>Monday</th>
         <th>Tuesday</th>
         <th>Wednesday</th>
         <th>Thursday</th>
         <th>Friday</th>
         <th>Saturday</th>
        </tr>
       <tr class="bg-danger">
        <th>8.00-9.30</th>
        <td>Python</td>
        <td>Python</td>
        <td>Python</td>
        <td>FREE SLOT</td>
        <td>Statistics</td>
        <td>FREE SLOT</td>
       </tr>
       <tr class="bg-primary">
        <th>9.45-11.15</th>
        <td>BEEE</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>Statistics</td>
        <td>FREE SLOT</td>
        <td>FWAD</td>
       </tr>
       <tr class="bg-danger">
        <th>11.30-12.15</th>
        <td align="center">LUNCH</td>
        <td>FREE SLOT</td>
        <td>Mentor meet</td>
        <td>Mentor meet</td>
        <td>Mentor meet</td>
        <td>Mentor meet</td>
      </tr>
      <tr class="bg-primary">
        <th>12.15-1.00</th>
        <td>Mentor meet</td>
        <td>LUNCH</td>
        <td>LUNCH</td>
        <td>LUNCH</td>
        <td>LUNCH</td>
        <td>LUNCH</td>
      </tr>
      <tr class="bg-danger">
        <th>1.15-2.44</th>
        <td>FREE SLOT</td>
        <td>Calculus</td>
        <td>FREE SLOT</td>
        <td>EDM</td>
        <td>FWAD</td>
        <td>FWAD</td>
      </tr>
      <tr class="bg-primary">
        <th>3.00-4.30</th>
        <td>Calculus</td>
        <td>FREE SLOT</td>
        <td>EDM</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
      </tr>
</table>
<br><br>

<h3>SUBJECT DETAILS</h3>
  <table class="table">
        <tr class="bg-primary">
            <th>S. No.</th>
            <th>Subject Name</th>
            <th>Subject Code</th>
        </tr>
        <tr class="bg-success">
            <td>1.</td>
            <td>Python</td>
            <td>19AI301</td>
       </tr>
       <tr class="bg-warning">
           <td>2.</td>
           <td>Calculus and Matrics</td>
           <td>19MA201</td>
       </tr>
       <tr class="bg-success">
        <td>3.</td>
        <td>Basic Electrical, Electronics and Measurement Engineering</td>
        <td>19EE305</td>
       </tr>
       <tr class="bg-warning">
        <td>4.</td>
        <td>Engineering Design and Modelling</td>
        <td>19AI302</td>
       </tr>
       <tr class="bg-success">
        <td>5.</td>
        <td>Statistics</td>
        <td>19MA211</td>
       </tr>
       <tr class="bg-warning">
        <td>6.</td>
        <td>Fundamentals of Web Application</td>
        <td>19AI414</td>
       </tr>

    </table>

</center>

</body>
</html>
```

## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
