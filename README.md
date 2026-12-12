EX-04 Slot Time Table using CSS and HTML

## AIM:

To write a html webpage page to display your slot timetable.

## ALGORITHM:

STEP 1
Create a Django-admin Interface.

STEP 2
Create an App inside the Django project.

STEP 2
Create a static folder uder the created App and insert HTML code.

STEP 3
Create a simple table using <table> tag in html with the relevant attributes.

STEP 4
Add rows using table row tag.

STEP 5
Add your course schedule using table tag.

STEP 6
Execute the program using runserver command.

## PROGRAM:
``` html

<html> 
<head>
    <title>Timetable</title>
</head>            
<title>Google <div class="Timetable"></div></title>
    <body> 
     <center> 
     <img src="/static/logo.png" height="150" width="800">
     </center>
      <h3 align="center">  SLOT TIME TABLE - JAI PRAJANA </h3>
        <table align="center" border="5" cellpadding="6" cellspacing="2" bgcolor="cyan">
        <tr>
          <th bgcolor="yellow">Day</th>    
          <th bgcolor="yellow">8-10</th>
          <th bgcolor="yellow">10-12</th>
          <th bgcolor="yellow">12-1</th>
          <th bgcolor="yellow">1-3</th>
          <th bgcolor="yellow">3-5</th>
        </tr>
        <tr>
           <th bgcolor="yellow">MONDAY </th>
           <td>STATICTICS </td>
           <td>MATHS FOR AI   </td>
           <td rowspan="6">L<br>U<br>N<br>C<br>H </td>
           <td>FREE SLOT   </td>
           <td>FWAD  </td>
        </tr>
        <tr>
            <th bgcolor="yellow">TUESDAY  </th>
            <td>FREE SLOT </td>
            <td>PYTHON</td>
            <td>EMPD   </td>
            <td>FREE SLOT </td>
         </tr> 
         <tr>
            <th bgcolor="yellow">WEDNESDAY </th>
            <td>STATICTICS </td>
            <td>FREE SLOT </td>
            <td>FREE SLOT   </td>
            <td>EMPD </td>
         </tr> 
         <tr>
            <th bgcolor="yellow">THURSDAY  </th>
            <td>FREE SLOT   </td>
            <td> PYTHON</td>
            <td>FWAD   </td>
            <td>FREE SLOT </td>
         </tr>
          <tr>
            <th bgcolor="yellow">FRIDAY    </th>
            <td>MATHS FOR AI  </td>
            <td>PYTHON    </td>
            <td>FREE SLOT  </td>
            <td>EDM </td>
         </tr>
         <tr>
            <th bgcolor="yellow">SATURDAY  </th>
            <td>MATHS FOR AI</td>
            <td>CAREER DEVELOPMENT </td>
            <td>FWAD</td>
            <td>EDM </td>
         </tr>
        </table>
        <br> 
        <table border="5" cellpadding="7" cellspacing="2" align="center">
         <tr>
           <th><h4>S.NO</h4></th>    
           <th><h4>SUBJECT CODE </h4></th>
           <th><h4>SUBJECT NAME </h4></th>
         </tr>
         <tr>
            <th>1.</th>
            <td>5P1-2</td>
            <td>PYTHON PROGRAMMING </td>
         </tr>
         <tr>
             <th>2.</th>
             <td>2H1-1</td>
             <td>STATICTICS AND NUMERICAL METHODS </td>
          </tr> 
          <tr>
             <th>3.</th>
             <td>5W1-1</td>
             <td>MATHS FOR AI  </td>
          </tr> 
          <tr>
             <th>4.</th>
             <td>4M1-2</td>
             <td>EDM</td>
          </tr>
           <tr>
             <th>5.</th>
             <td>5T1-2</td>
             <td>EMPD</td>
          </tr>
          <tr>
             <th>6.</th>
             <td>6H1-1</td>
             <td>FUNDAMENDALS OF WEB APPLICATION DEVELOPMENT   </td>
          </tr>
          <tr>
             <th>6.</th>
             <td>3F1-1</td>
             <td> CAREER DEVELOPMENT</td>
          </tr>
         </table>   
    </body>
</html>
```

## OUTPUT:
<img width="1452" height="1083" alt="Jai Prajana Slot Timetable" src="https://github.com/user-attachments/assets/74a666eb-8d7c-4eae-8e77-4f0dd7cdfc85" />


## RESULT:

The program for creating slot timetable using basic HTML tags is executed successfully.


