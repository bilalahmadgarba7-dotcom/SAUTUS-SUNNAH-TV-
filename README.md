git commit -am "feat: Finalize website features and improvements"git push origin main
{
  "name": "sautus-sunnah-tv",
  "version": "1.0.0",
  "description": "Islamic website for Sautus-Sunnah TV with Quran, Hadith search, Zakat & inheritance calculators, and AI Q&A.",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "axios": "^1.6.0",
    "express": "^4.18.2"
  }
}const express = require("express");
const path = require("path");

const app = express();
const PORT = process.env.PORT || 3000;

// Serve static files
app.use(express.static(path.join(__dirname, "public")));

// API endpoint placeholder for future AI integration
app.get("/api/ask", (req, res) => {
  res.json({ answer: "AI tambaya/amsa za a saka nan daga baya in an haɗa OpenAI." });
});

// Start server
app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);<!DOCTYPE html>
<html lang="ha">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sautus-Sunnah TV</title>
  <style>
    body { font-family: Arial, sans-serif; text-align: center; margin: 20px; }
    header { background: #008080; color: white; padding: 15px; border-radius: 10px; }
    nav a { margin: 0 10px; text-decoration: none; color: #008080; font-weight: bold; }
    section { margin: 20px 0; padding: 15px; border: 1px solid #ddd; border-radius: 8px; }
    footer { margin-top: 20px; background: #008080; color: white; padding: 10px; border-radius: 10px; }
    input, button { padding: 8px; margin: 5px; }
  </style>
</head>
<body>
  <header>
    <h1>🌙 Barka da zuwa Sautus-Sunnah TV</h1>
    <p>Ku huta da Qur'ani, Hadisi, Ilimin Addini, da Lissafin Zakka & Gado</p>
  </header>

  <nav>
    <a href="#quran">🔎 Qur'an & Hadith Search</a>
    <a href="#zakat">📊 Zakat Calculator</a>
    <a href="#inheritance">⚖️ Inheritance Calculator</a>
    <a href="#contact">📲 Tuntuɓi Mu</a>
  </nav>

  <section id="quran">
    <h2>🔎 Search Qur'an & Hadith</h2>
    <input type="text" id="search" placeholder="Shigar da kalma…">
    <button onclick="searchQH()">Search</button>
    <p id="result"></p>
  </section>

  <section id="zakat">
    <h2>📊 Zakat Calculator</h2>
    <input type="number" id="wealth" placeholder="Shigar da dukiya (₦)">
    <button onclick="calcZakat()">Lissafa</button>
    <p id="zakatResult"></p>
  </section>

  <section id="inheritance">
    <h2>⚖️ Inheritance Calculator</h2>
    <input type="number" id="total" placeholder="Shigar da jimillar gado (₦)">
    <button onclick="calcInheritance()">Lissafa</button>
    <p id="inheritResult"></p>
  </section>

  <section id="contact">
    <h2>📲 Tuntuɓi Mu</h2>
    <p>
      <a href="https://whatsapp.com/channel/0029Vb6hA8O2UPBLzlHY240E">WhatsApp</a> |
      <a href="https://www.facebook.com/profile.php?id=61579164389714">Facebook</a> |
      <a href="https://youtube.com/@sautus_sunnahtv?si=ZwPg3FnP8Jk29oCZ">YouTube</a>
    </p>
  </section>

  <footer>
    <p>© 2025 Sautus-Sunnah TV | Created by Bilal Kurfee</p>
  </footer>

  <script>
    function searchQH() {
      let term = document.getElementById("search").value;
      document.getElementById("result").innerText = "Sakamako don: " + term + " (Za a haɗa API daga baya)";
    }

    function calcZakat() {
      let wealth = document.getElementById("wealth").value;
      if (wealth > 0) {
        let zakat = wealth * 0.025;
        document.getElementById("zakatResult").innerText = "Zakkatinka: ₦" + zakat;
      }
    }

    function calcInheritance() {
      let total = document.getElementById("total").value;
      if (total > 0) {
        document.getElementById("inheritResult").innerText =
          "Misali: Miji 1/4 = ₦" + (total * 0.25) + " | 'Ya'ya ragowar";
      }
    }
  </script>
</body>
</html># 🌙 Sautus-Sunnah TV Website

Wannan website ɗin ya ƙunshi:
- 🔎 Qur'an & Hadith search
- 📊 Zakat calculator
- ⚖️ Inheritance calculator
- 📲 WhatsApp, Facebook, YouTube links
- ✨ AI Q&A (za a haɗa daga baya)

## Created by
**Bilal Kurfee**
});
