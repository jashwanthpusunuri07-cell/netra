<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>add numbers</title>
</head>
<body>
  <h2> two numbers </h2>
  <input type="number" id="num1" placeholder="Enter num1">
  <input type="number" id="num2" placeholder="Enter num2">
  <button type="button" onclick="addnumber()">Add</button>
  <br/> <br/>
  <h3 id="result"> </h3>
  <script>
    function addnumber() {
        const a = Number(document.getElementById("num1").value);
        const b = Number(document.getElementById("num2").value);
        const sum = a + b;
        document.getElementById("result").innerHTML = "Addition=" + sum;
    }
</script>
</body>
</html>
