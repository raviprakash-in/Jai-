<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AI Image Generator Tool</title>

  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #111827, #312e81);
      color: white;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }

    .box {
      width: 100%;
      max-width: 600px;
      background: rgba(255, 255, 255, 0.12);
      padding: 25px;
      border-radius: 20px;
      box-shadow: 0 20px 50px rgba(0,0,0,0.4);
      text-align: center;
    }

    h1 {
      margin-bottom: 10px;
    }

    textarea {
      width: 100%;
      height: 120px;
      border: none;
      border-radius: 12px;
      padding: 15px;
      font-size: 16px;
      resize: none;
      outline: none;
      box-sizing: border-box;
    }

    button {
      margin-top: 15px;
      width: 100%;
      padding: 14px;
      border: none;
      border-radius: 12px;
      font-size: 17px;
      font-weight: bold;
      cursor: pointer;
      background: #facc15;
      color: #111827;
    }

    button:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    img {
      margin-top: 20px;
      width: 100%;
      border-radius: 15px;
      display: none;
    }

    .error {
      margin-top: 15px;
      color: #fecaca;
    }

    .credit {
      margin-top: 18px;
      font-size: 14px;
      opacity: 0.8;
    }
  </style>
</head>

<body>
  <div class="box">
    <h1>AI Image Generator</h1>
    <p>Prompt likho aur image generate karo</p>

    <textarea id="prompt" placeholder="Example: Cute Baby Krishna in Vrindavan, 3D devotional style, soft golden light"></textarea>

    <button id="btn" onclick="generateImage()">Generate Image</button>

    <p id="error" class="error"></p>

    <img id="result" />

    <div class="credit">Created by Ravi Prakash</div>
  </div>

  <script>
    async function generateImage() {
      const prompt = document.getElementById("prompt").value;
      const btn = document.getElementById("btn");
      const img = document.getElementById("result");
      const error = document.getElementById("error");

      error.textContent = "";
      img.style.display = "none";
      btn.disabled = true;
      btn.textContent = "Generating...";

      try {
        const response = await fetch("/generate-image", {
          method: "POST",
          headers: {
            "Content-Type": "application/json"
          },
          body: JSON.stringify({ prompt })
        });

        const data = await response.json();

        if (!response.ok) {
          throw new Error(data.error || "Something went wrong");
        }

        img.src = data.image;
        img.style.display = "block";

      } catch (err) {
        error.textContent = err.message;
      }

      btn.disabled = false;
      btn.textContent = "Generate Image";
    }
  </script>
</body>
</html>
