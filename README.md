--- 

## 👤 Grupo 

Pedro Manzo Yokoo                   556115 

Fernando Fernandes Prado            557982 

Guilherme Camasmie Laiber de Jesus  554894 

---
# 📡 IoT – Simulação via Google Colab

Este projeto demonstra como **simular um dispositivo IoT** enviando dados para uma API Java hospedada no **Render**, utilizando apenas o **Google Colab**.

Assim conseguimos demonstrar o fluxo IoT → Backend sem precisar de Arduino ou ESP32.

---

## 🔗 Endpoint utilizado

A API exposta no Render para testes:

```
https://healthhub-javaiot.onrender.com/api/chat/mensagem?msg=SEU_TEXTO_AQUI
```

Essa rota recebe uma mensagem simulando um sensor enviando dados.

---

## 🧪 1. Teste IoT direto no Colab

Use esta célula no Google Colab para simular um sensor enviando mensagem ao servidor Java:

```python
import requests

BASE_URL = "https://healthhub-javaiot.onrender.com"

params = {"msg": "sensor ativado"}

response = requests.get(f"{BASE_URL}/api/chat/mensagem", params=params)

print("STATUS:", response.status_code)
print("RESPOSTA:", response.text)
```

---

## 🖥️ 2. Interface HTML diretamente no Colab

Também é possível criar uma pequena interface web dentro do Colab para simular painéis IoT.

Cole este código em outra célula:

```python
from IPython.display import HTML

html = """
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Dashboard IoT</title>
<style>
    body {
        font-family: Arial;
        background: #fafafa;
        margin-top: 40px;
        display: flex;
        justify-content: center;
    }
    .box {
        width: 90%;
        max-width: 600px;
        background: white;
        padding: 20px;
        border-radius: 12px;
        box-shadow: 0 0 10px #0002;
    }
    input, button {
        width: 100%;
        padding: 12px;
        margin-top: 10px;
        border-radius: 8px;
        border: 1px solid #ccc;
    }
    button {
        background: #0078ff;
        color: white;
        border: none;
    }
    .resp {
        background: #eef;
        margin-top: 10px;
        padding: 12px;
        border-radius: 8px;
        white-space: pre-wrap;
    }
</style>
</head>
<body>

<div class="box">
    <h2>🌡️ IoT – Enviar Dado do Sensor</h2>

    <input id="msg" placeholder="Ex: Sensor detectou vibração" />
    <button onclick="send()">Enviar</button>

    <div id="resposta" class="resp"></div>
</div>

<script>
const BASE_URL = "https://healthhub-javaiot.onrender.com";

async function send() {
    const message = document.getElementById("msg").value;
    const box = document.getElementById("resposta");

    box.innerHTML = "⌛ Enviando para o servidor...";

    try {
        const url = `${BASE_URL}/api/chat/mensagem?msg=${encodeURIComponent(message)}`;
        const response = await fetch(url);

        if (!response.ok) {
            box.innerHTML = "⚠️ Erro no servidor.";
            return;
        }

        const text = await response.text();
        box.innerHTML = text;

    } catch (e) {
        box.innerHTML = "⚠️ Falha de conexão. Render pode estar acordando.";
    }
}
</script>
</body>
</html>
"""

HTML(html)
```

---

## ✔️ Resultado

Com isso, seu Colab consegue:

* simular mensagens enviadas por sensores;
* comunicar com a **API Java Spring Boot** no Render;
* exibir respostas da IA em tempo real como se fosse um dispositivo IoT.

---
