# Ex02 Time Table
## Date: 28-11-2026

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
<!DOCTYPE html>
<html>
<head>
  <title>Timetable</title>
</head>
<body>
  <center>
    <img src="logo.png" height="150" width="800" alt="College Logo">
  </center>

  <h3 align="center">SLOT TIME TABLE - Kishore Kumar P (26002452)</h3>

  <table align="center" border="5" cellpadding="8" cellspacing="2" bgcolor="pink">
    <tr bgcolor="brown">
      <th><font color="white">Day/Time</font></th>
      <th><font color="white">Monday</font></th>
      <th><font color="white">Tuesday</font></th>
      <th><font color="white">Wednesday</font></th>
      <th><font color="white">Thursday</font></th>
      <th><font color="white">Friday</font></th>
      <th><font color="white">Saturday</font></th>
    </tr>

    <tr align="center">
      <th bgcolor="brown"><font color="white">8:00 - 9:30</font></th>
      <td>FREE SLOT</td>
      <td>Mathematics AI</td>
      <td>Mathematics AI</td>
      <td>Python</td>
      <td>Mathematics AI</td>
      <td>Python</td>
    </tr>

    <tr align="center">
      <th bgcolor="brown"><font color="white">9:45 - 11:14</font></th>
      <td>Python</td>
      <td>Engineering Design</td>
      <td>FREE SLOT</td>
      <td>Web Application</td>
      <td>FREE SLOT</td>
      <td>Communication English</td>
    </tr>

    <tr align="center">
      <th bgcolor="brown"><font color="white">11:15 - 1:14</font></th>
      <td colspan="6"><b>LUNCH BREAK</b></td>
    </tr>

    <tr align="center">
      <th bgcolor="brown"><font color="white">1:15 - 2:45</font></th>
      <td>Web Application</td>
      <td>Engineering Mechanics</td>
      <td>FREE SLOT</td>
      <td>Communication English</td>
      <td>Web Application</td>
      <td>FREE SLOT</td>
    </tr>

    <tr align="center">
      <th bgcolor="brown"><font color="white">3:00 - 4:30</font></th>
      <td>Digital Electronics</td>
      <td>FREE SLOT</td>
      <td>Engineering Mechanics</td>
      <td>Engineering Design</td>
      <td>Digital Electronics</td>
      <td>FREE SLOT</td>
    </tr>
  </table>

  <br>

  <table border="5" cellpadding="7" cellspacing="2" align="center">
    <tr>
      <th><h4>S.No.</h4></th>
      <th><h4>Subject Code</h4></th>
      <th><h4>Subject Name</h4></th>
    </tr>

    <tr align="center">
      <th>1.</th>
      <td>19AI301</td>
      <td>Python Programming</td>
    </tr>

    <tr align="center">
      <th>2.</th>
      <td>19AI414</td>
      <td>Fundamentals of Web Application Development</td>
    </tr>

    <tr align="center">
      <th>3.</th>
      <td>19EE404</td>
      <td>Digital Electronics</td>
    </tr>

    <tr align="center">
      <th>4.</th>
      <td>19MA220</td>
      <td>Mathematics AI</td>
    </tr>

    <tr align="center">
      <th>5.</th>
      <td>19AI302</td>
      <td>Engineering Design</td>
```

## OUTPUT

![alt text](<Screenshot 2026-11-28 195459.png>)


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
