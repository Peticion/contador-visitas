<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    body {
      margin: 0;
      padding: 10px;
      font-family: Arial, sans-serif;
      background: #fff;
      text-align: center;
    }
    .titulo {
      font-size: 20px;
      color: #e67e22;
      font-weight: bold;
    }
    .contador {
      font-size: 36px;
      color: #2c3e50;
      font-weight: bold;
      margin-top: 10px;
    }
  </style>
</head>
<body>
  <div class="titulo">ERES EL VISITANTE Nº</div>
  <div class="contador" id="contador">...</div>

  <script>
    fetch("https://script.google.com/a/macros/ief.edu.co/s/AKfycbxdA_QF4oY0QZ3-n3soYga-lc7dLTMAiaS9SxBeK5XXAn-fAz6t0Xys4uVfsKRrelJ0/exec")
      .then(res => res.json())
      .then(data => {
        document.getElementById("contador").textContent = data.contador.toLocaleString("es-CO");
      })
      .catch(() => {
        document.getElementById("contador").textContent = "Error";
      });
  </script>
</body>
</html>
