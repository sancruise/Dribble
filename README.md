# Project Responsive Web Design using Bootstrap
## Date:3/12/26

## AIM:
To create a simplified clone of Dribbble (https://dribbble.com/) landing page.


## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Insert the necessary CSS and JavaScript files as external in order to use Bootstrap.

### Step 5:
Create a HTML file and include the needed Bootstrap components.

### Step 6:
Publish the website in the LocalHost.

## PROGRAM :
index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <!-- Navigation Bar -->
    <nav class="navbar navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
        </div>
    </nav>

    <!-- Main Content -->
    <div class="container mt-5">

        <h2 class="text-center mb-4">Class Timetable</h2>

        <div class="table-responsive">
            <table class="table table-bordered table-striped table-hover text-center">

                <thead class="table-primary">
                    <tr>
                        <th>Day</th>
                        <th>9:00 - 10:00</th>
                        <th>10:00 - 11:00</th>
                        <th>11:00 - 12:00</th>
                        <th>1:00 - 2:00</th>
                        <th>2:00 - 3:00</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <th>Monday</th>
                        <td>Python</td>
                        <td>Maths</td>
                        <td>English</td>
                        <td>DBMS</td>
                        <td>Lab</td>
                    </tr>

                    <tr>
                        <th>Tuesday</th>
                        <td>Java</td>
                        <td>Physics</td>
                        <td>Maths</td>
                        <td>Python</td>
                        <td>Lab</td>
                    </tr>

                    <tr>
                        <th>Wednesday</th>
                        <td>DBMS</td>
                        <td>English</td>
                        <td>Python</td>
                        <td>Java</td>
                        <td>Maths</td>
                    </tr>

                    <tr>
                        <th>Thursday</th>
                        <td>Maths</td>
                        <td>Python</td>
                        <td>Java</td>
                        <td>Lab</td>
                        <td>DBMS</td>
                    </tr>

                    <tr>
                        <th>Friday</th>
                        <td>English</td>
                        <td>DBMS</td>
                        <td>Maths</td>
                        <td>Python</td>
                        <td>Java</td>
                    </tr>
                </tbody>

            </table>
        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-primary text-white text-center p-3 mt-5">
        <p class="mb-0">Created by Sanjith (26014166) | CSE Department</p>
    </footer>

</body>
</html>
```



## OUTPUT:
<img width="1907" height="957" alt="image" src="https://github.com/user-attachments/assets/78558624-c612-4cf5-80d4-659bd60bae22" />


## RESULT:
The Project for responsive web design using Bootstrap is completed successfully.
