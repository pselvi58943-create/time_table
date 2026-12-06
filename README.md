# Ex04 Time Table
# Date:12/10/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<!DOCTYPE html>
<html>
<head>
<title>My Slot Time Table</title>
<style>
body{font-family:Arial;background:#f0f4ff;margin:0;padding:20px;text-align:center}
h1{color:#1a237e}
p{color:#555}
table{margin:auto;background:white;border-collapse:collapse;width:98%;box-shadow:0 5px 20px #ccc;border-radius:10px;overflow:hidden}
th{padding:15px;background:#1a237e;color:white;font-size:14px}
td{border:1px solid #eee;padding:14px;font-size:14px}
.time{background:#e8eaf6;font-weight:bold;color:#1a237e}
.sub{font-weight:bold}
.blank{color:#bbb;font-size:20px}
</style>
</head>
<body>
<h1>📅 SLOT TIME TABLE</h1>
<p>Semester Time Table | 2026</p>

<table>
<tr>
<th>TIME</th><th>MONDAY</th><th>TUESDAY</th><th>WEDNESDAY</th><th>THURSDAY</th><th>FRIDAY</th><th>SATURDAY</th>
</tr>

<tr>
<td class="time">8.00 - 9.30</td>
<td class="sub">Fundamental of Web Application Development</td>
<td class="sub">Fundamental of Web Application Development</td>
<td class="sub">Python</td>
<td class="sub">Python</td>
<td class="sub">Digital Electronics</td>
<td class="sub">Calculus and Matrix Algebra</td>
</tr>

<tr>
<td class="time">9.45 - 11.15</td>
<td class="sub">Python</td>
<td class="sub">Engineering Mechanics and Product Development</td>
<td class="blank">-</td>
<td class="sub">Engineering Mechanics and Product Development</td>
<td class="blank">-</td>
<td class="sub">Engineering Design and Modelling</td>
</tr>

<tr>
<td class="time">1.15 - 2.45</td>
<td class="blank">-</td>
<td class="sub">Digital Electronics</td>
<td class="blank">-</td>
<td class="sub">Engineering Design and Modelling</td>
<td class="blank">-</td>
<td class="sub">Fundamental of Web Application Development</td>
</tr>

<tr>
<td class="time">3.00 - 4.30</td>
<td class="blank">-</td>
<td class="blank">-</td>
<td class="sub">Calculus and Matrix Algebra</td>
<td class="blank">-</td>
<td class="blank">-</td>
<td class="blank">-</td>
</tr>
</table>

<p>© My Time Table</p>
</body>
</html>
```
# OUTPUT
<img width="1352" height="750" alt="Screenshot 2026-12-06 152511" src="https://github.com/user-attachments/assets/00b0a377-95f4-4198-9620-3b56f9592316" />


# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
