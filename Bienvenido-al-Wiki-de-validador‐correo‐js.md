Welcome to the validador-correo-js wiki!
from pathlib import Path

# Crear contenido de los archivos
index_html = """<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Validador de Correo</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <h1>Validador de Correo</h1>
        <input type="email" id="emailInput" placeholder="Ingresa tu correo">
        <p id="message"></p>
        <button id="submitButton" disabled>Enviar</button>
    </div>
    <script src="script.js"></script>
</body>
</html>
"""

styles_css = """body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
}
.container {
    background: white;
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
    text-align: center;
}
input {
    padding: 10px;
    font-size: 16px;
    width: 80%;
    margin-bottom: 10px;
}
#message {
    font-weight: bold;
}
button {
    padding: 10px 20px;
    font-size: 16px;
    cursor: not-allowed;
}
.valid {
    color: green;
}
.invalid {
    color: red;
}
"""

script_js = """document.getElementById('emailInput').addEventListener('input', function () {
    const email = this.value;
    const message = document.getElementById('message');
    const button = document.getElementById('submitButton');

    const regex = /^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$/;

    if (regex.test(email)) {
        message.textContent = 'Correo válido ✅';
        message.className = 'valid';
        button.disabled = false;
        button.style.cursor = 'pointer';
    } else {
        message.textContent = 'Formato inválido de correo electrónico ❌';
        message.className = 'invalid';
        button.disabled = true;
        button.style.cursor = 'not-allowed';
    }
});
"""

# Crear el archivo README.md con el documento completo
readme_md = """
# Validador de Correo en JavaScript

```html
<!-- -->

