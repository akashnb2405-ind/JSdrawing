# JSdrawing
Ex.No:07 JAVASCRIPT-BASED DRAWING APPLICATION
Date:
AIM
To develop a JavaScript-based drawing application using HTML5 Canvas to draw shapes such as Line, Rectangle, and Circle.

ALGORITHM
Create an HTML page.
Add a <canvas> element to create the drawing area.
Add a drop-down list to select the shape (Line, Rectangle, or Circle).
Obtain the canvas context using getContext("2d").
Capture the starting coordinates when the mouse button is pressed (mousedown).
Capture the ending coordinates when the mouse button is released (mouseup).
Determine the selected shape from the drop-down list.
Draw the selected shape:
Use moveTo() and lineTo() for a line.
Use strokeRect() for a rectangle.
Use arc() for a circle.
Display the drawn shape on the canvas.
PROGRAM
OUTPUT
RESULT
A JavaScript-based drawing application was successfully developed using HTML5 Canvas. The application enables users to draw Lines, Rectangles, and Circles interactively using mouse events.


##HTML Code:

```

<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Drawing Application</title>

    <style>
        body {
            text-align: center;
            font-family: Arial, sans-serif;
            background-color: lightgray;
        }

        h1 {
            color: blue;
        }

        select {
            padding: 8px;
            margin: 15px;
        }

        canvas {
            border: 2px solid black;
            background-color: white;
            cursor: crosshair;
        }

        button {
            padding: 10px 20px;
            background-color: blue;
            color: white;
            border: none;
            cursor: pointer;
        }
    </style>
</head>

<body>

    <h1>JavaScript Drawing Application</h1>

    <label>Select Shape:</label>

    <select id="shape">
        <option value="line">Line</option>
        <option value="rectangle">Rectangle</option>
        <option value="circle">Circle</option>
    </select>

    <br><br>

    <canvas id="canvas" width="600" height="400"></canvas>

    <br><br>

    <button onclick="clearCanvas()">Clear Canvas</button>

    <script>
        const canvas = document.getElementById("canvas");
        const ctx = canvas.getContext("2d");

        let startX, startY;

        canvas.addEventListener("mousedown", function(e) {
            startX = e.offsetX;
            startY = e.offsetY;
        });

        canvas.addEventListener("mouseup", function(e) {

            let endX = e.offsetX;
            let endY = e.offsetY;

            let shape = document.getElementById("shape").value;

            ctx.beginPath();
            ctx.strokeStyle = "black";
            ctx.lineWidth = 2;

            if (shape === "line") {
                ctx.moveTo(startX, startY);
                ctx.lineTo(endX, endY);
                ctx.stroke();
            }

            else if (shape === "rectangle") {
                ctx.strokeRect(
                    startX,
                    startY,
                    endX - startX,
                    endY - startY
                );
            }

            else if (shape === "circle") {
                let radius = Math.sqrt(
                    Math.pow(endX - startX, 2) +
                    Math.pow(endY - startY, 2)
                );

                ctx.arc(startX, startY, radius, 0, 2 * Math.PI);
                ctx.stroke();
            }

        });

        function clearCanvas() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
        }
    </script>

</body>
</html>

```