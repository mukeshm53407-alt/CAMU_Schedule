# Ex08 CAMU Schedule using Bootstrap
## Date:05-12-2026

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
~~~
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>CAMU Schedule</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body>

     <!-- Navigation Bar -->
<nav class="navbar navbar-dark bg-primary">
    <div class="container">
        <a class="navbar-brand fw-bold" href="#">
            CAMU Schedule
        </a>
    </div>
</nav>
<!-- Main Content -->
<div class="container my-5">

    <div class="text-center mb-4">

        <h2 class="fw-bold text-primary">
            Class Timetable
        </h2>

        <p class="text-muted">
            Daily College Schedule
        </p>

    </div>

</div>
<!-- Timetable -->
<div class="table-responsive">

    <table class="table table-bordered table-striped table-hover text-center align-middle">

        <thead class="table-primary">
            <tr>
                <th>Day</th>
                <th>08:00 - 09:29</th>
                <th>09:45 - 11:14</th>
                <th>11:15 - 01:00</th>
                <th>01:15 - 02:44</th>
                <th>03:00 - 04:29</th>
            </tr>
        </thead>

        <tbody>

            <tr>
                <th>Monday</th>
                <td>Computer Architecture</td>
                <td>Python Programming</td>
                <td>Lunch Break</td>
                <td>Japanese</td>
                <td>FOWA</td>
            </tr>

            <tr>
                <th>Tuesday</th>
                <td>Communicative English</td>
                <td>Communicative English</td>
                <td>Lunch Break</td>
                <td>Free</td>
                <td>Free</td>
            </tr>

            <tr>
                <th>Wednesday</th>
                <td>Calculus and Matrix</td>
                <td>Free</td>
                <td>Lunch Break</td>
                <td>Free</td>
                <td>EMPD</td>
            </tr>

            <tr>
                <th>Thursday</th>
                <td>Python Programming</td>
                <td>Japanese Language</td>
                <td>Lunch Break</td>
                <td>FOWA</td>
                <td>EMPD</td>
            </tr>

            <tr>
                <th>Friday</th>
                <td>Python Programming</td>
                <td>Free</td>
                <td>Lunch Break</td>
                <td>Free</td>
                <td>Free</td>
            </tr>

            <tr>
                <th>Saturday</th>
                <td>Calculus and Matrix</td>
                <td>Computer Architecture</td>
                <td>Lunch Break</td>
                <td>FOWA</td>
                <td>Free</td>
            </tr>

        </tbody>

    </table>

</div>
<!-- Footer -->
<div class="text-center mt-4 p-3 bg-primary text-white rounded">

    <h5 class="mb-1">
        Designed by Mukesh
    </h5>

    <p class="mb-0">
        CSE Department
    </p>

</div>
</body>
</html>
~~~

## OUTPUT:
![alt text](<Screenshot 2026-12-04 185536.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
