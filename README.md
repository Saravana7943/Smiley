# Ex07 Smiley Drawing using HTML5 Canvas
## Date:19/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```

<html>
<head>
    <title>Smiley</title>
    <style>
        body {
            background-color: #050807;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }

        canvas {
            border: 8px solid #00FF88;
            box-shadow: 0 0 20px #00FF88;
        }
    </style>
</head>
<body>

    <canvas id="smilie" height="400" width="400"></canvas>

    <script>
        var v = document.getElementById('smilie');
        var ctr = v.getContext('2d');

        ctr.beginPath();
        ctr.arc(200, 215, 160, 0, 2 * Math.PI);
        ctr.fillStyle = "#00FF88";
        ctr.fill();

        ctr.beginPath();
        ctr.ellipse(140, 160, 35, 18, 0, 0, 2 * Math.PI);
        ctr.fillStyle = "black";
        ctr.fill();

        ctr.beginPath();
        ctr.ellipse(260, 160, 35, 18, 0, 0, 2 * Math.PI);
        ctr.fillStyle = "black";
        ctr.fill();

        ctr.beginPath();
        ctr.moveTo(105, 225);
        ctr.bezierCurveTo(130, 300, 270, 300, 295, 225);
        ctr.strokeStyle = "black";
        ctr.lineWidth = 14;
        ctr.lineCap = "round";
        ctr.stroke();

        ctr.font = "bold 18px Arial";
        ctr.fillStyle = "#00FF88";
        ctr.fillText("SARAVANAKUMAR (26011394)", 55, 40);
    </script>

</body>
</html>


```


## OUTPUT
![alt text](<Screenshot 2026-12-19 233712 copy.png>)
![alt text](<Screenshot 2026-12-19 233729.png>)



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
