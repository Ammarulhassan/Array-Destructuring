# Array-Destructuring
<!DOCTYPE html>
<html>
<head>
    <title>Destructuring Example</title>
</head>
<body>

<h2>Array Destructuring</h2>
<p id="arrayResult"></p>

<script>
    // Array create ki
    let colors = ["Red", "Green", "Blue"];

    // Destructuring
    let [firstColor, secondColor, thirdColor] = colors;

    // Output
    document.getElementById("arrayResult").innerHTML =
        "First: " + firstColor + "<br>" +
        "Second: " + secondColor + "<br>" +
        "Third: " + thirdColor;

    console.log(firstColor, secondColor, thirdColor);
</script>

</body>
</html>
