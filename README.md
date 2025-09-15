<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>TruthLens Demo</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: linear-gradient(to right, #f0f8ff, #e6f7ff);
    text-align: center;
    padding: 50px;
  }
  h1 {
    color: #1a1a1a;
    text-shadow: 1px 1px 3px #888;
  }
  textarea {
    width: 400px;
    height: 120px;
    font-size: 16px;
    padding: 10px;
    border-radius: 10px;
    border: 2px solid #888;
    resize: none;
  }
  button {
    margin-top: 20px;
    padding: 12px 25px;
    font-size: 18px;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    background: linear-gradient(to right, #6a11cb, #2575fc);
    color: white;
    transition: 0.3s;
  }
  button:hover {
    transform: scale(1.05);
  }
  #result {
    margin-top: 30px;
    font-size: 22px;
    font-weight: bold;
    padding: 20px;
    border-radius: 15px;
    width: 60%;
    margin-left: auto;
    margin-right: auto;
  }
  .true {
    background-color: #c6f6d5;
    color: #276749;
    border: 2px solid #276749;
  }
  .false {
    background-color: #feb2b2;
    color: #9b2c2c;
    border: 2px solid #9b2c2c;
  }
</style>
</head>
<body>

<h1>🌐 TruthLens Demo</h1>
<p>Check news or social media text for truth!</p>

<textarea id="inputText" placeholder="Type news text here..."></textarea><br>
<button onclick="analyzeText()">Analyze</button>

<div id="result"></div>

<script>
function analyzeText() {
  const text = document.getElementById("inputText").value.toLowerCase();
  const resultDiv = document.getElementById("result");

  // Demo logic for coloring
  if (!text) {
    resultDiv.innerText = "Please type some text to analyze!";
    resultDiv.className = "";
    return;
  }

  if (text.includes("vaccine") || text.includes("cure") || text.includes("fake")) {
    resultDiv.innerText = "❌ False: This seems to be misinformation!";
    resultDiv.className = "false";
  } else {
    resultDiv.innerText = "✅ True: This seems correct!";
    resultDiv.className = "true";
  }
}
</script>

</body>
</html>
