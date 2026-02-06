from IPython.display import display, HTML

html_code = """
<!DOCTYPE html>
<html>
<head>
<style>
body {
  margin: 0;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: pink;
}

#text {
  font-family: Arial, sans-serif;
  font-size: 30px;
  font-weight: bold;
  animation: bubble 1.2s infinite;
}

@keyframes bubble {
  0%   { transform: scale(1); }
  25%  { transform: scale(1.2); }
  50%  { transform: scale(1); }
  75%  { transform: scale(1.2); }
  100% { transform: scale(1); }
}
</style>
</head>
<body>
  <div id="text">Good morning, cutie ☀️😊</div>
</body>
</html>
"""

display(HTML(html_code))
