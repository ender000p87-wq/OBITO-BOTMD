<div align="center">
  <h1>⛩️ ObitoBot-MD 👁️</h1>
  <p><i>"La realidad siempre es cruel... pero yo daré forma a un nuevo mundo."</i></p>
</div>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=B00020&center=true&vCenter=true&width=435&lines=BIENVENIDO+AL+REPOSITORIO;OBITOBOT-MD;KAMUI+ACTIVADO;CREADO+POR+JOSE+ESTEBAN" alt="Typing SVG">

  <p align="center">
    <a href="https://github.com/JoseEsteban/ObitoBot-MD"><img src="https://img.shields.io/github/stars/JoseEsteban/ObitoBot-MD?style=for-the-badge&logo=github&color=8B0000" alt="GitHub stars"></a>
    <img src="https://img.shields.io/badge/license-MIT-B00020?style=for-the-badge" alt="License">
    <br>
    <a href="https://wa.me/18092192504"><img src="https://img.shields.io/badge/WhatsApp-Soporte-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Support WhatsApp"></a>
  </p>
</div>

---

> [!WARNING]
> **AVISO IMPORTANTE** — Este bot no está afiliado con `WhatsApp Inc.`. El uso indebido (spam, etc.) podría resultar en la `suspensión` de tu cuenta de WhatsApp.
> **Úsalo bajo tu propio riesgo y responsabilidad.**

> **`ObitoBot-MD`** es una versión personalizada, con identidad e interfaz propias, de un bot de WhatsApp Multi Device de código abierto basado en la librería **Baileys**. Ambientado en el universo de **Obito Uchiha** y la Cuarta Guerra Mundial Ninja: Akatsuki, el Sharingan, el Rinnegan y la dimensión Kamui.

---

## 👁️ Identidad del proyecto

* **Nombre:** ObitoBot-MD
* **Owner:** José Esteban
* **Temática:** Obito Uchiha — oscura, Akatsuki, Kamui, Sharingan y Rinnegan.
* **Personalidad:** el bot responde con frases serias y oscuras propias del personaje ("Kamui activado...", "La realidad siempre es cruel.", "El objetivo ha sido absorbido por Kamui.").

---

## 📥 Instalación

### Herramientas necesarias

Necesitas **Node.js** (≥ 18), **git** y (opcionalmente) **ffmpeg** para funciones multimedia. Puedes desplegarlo en Termux, un VPS, Cloud Shell o cualquier host compatible con Node.js.

<details>
<summary><b>🪼 Instalación en Termux</b></summary>

```bash
termux-setup-storage
```

```bash
pkg update && pkg upgrade && pkg install -y git nodejs ffmpeg imagemagick yarn
```

```bash
git clone https://github.com/JoseEsteban/ObitoBot-MD && cd ObitoBot-MD
```

```bash
yarn install
```

```bash
npm start
```

> Cuando el sistema te pregunte: `(Y/I/N/O/D/Z) [default=N]`, escribe **"y"** y presiona **ENTER**.

</details>

<details>
<summary><b>🚀 Instalación en un VPS / Cloud Shell</b></summary>

```bash
git clone https://github.com/JoseEsteban/ObitoBot-MD && cd ObitoBot-MD
```

```bash
yarn install && npm install
```

```bash
npm start
```

> Asegúrate de que tu entorno tenga Node.js instalado.

</details>

<details>
<summary><b>✨ Reactivar si se detuvo (Termux)</b></summary>

```bash
cd && cd ObitoBot-MD && npm start
```

</details>

<details>
<summary><b>🔄 Vincular con un nuevo código</b></summary>

```bash
cd ObitoBot-MD
rm -rf ObitoSessions
npm start
```

</details>

<details>
<summary><b>🐝 Mantenerlo activo 24/7 (Termux)</b></summary>

```bash
termux-wake-lock && npm i -g pm2 && pm2 start index.js && pm2 save && pm2 logs
```

</details>

> [!NOTE]
> Este proyecto también se puede desplegar en Heroku, Render, Railway u otro host compatible con Node.js. Sigue la guía del host que elijas usando este repositorio.

---

## ⛩️ Características

| Característica                 | Descripción                                                 | Estado |
| :------------------------------ | :----------------------------------------------------------- | :----: |
| 🎵 **Descargas Multimedia**     | Descarga música y videos de múltiples plataformas.           |    ✅   |
| 🎨 **Fábrica de Stickers**      | Crea stickers de imágenes, videos o GIFs, con o sin fondo.   |    ✅   |
| 🛡️ **Guardián de Grupos**      | Anti-enlaces, anti-spam, bienvenidas y más.                  |    ✅   |
| 🎮 **Zona de Juegos**           | Diviértete con P-P-T, Tic-Tac-Toe y un sistema RPG.          |    ✅   |
| 🤖 **Inteligencia Artificial**  | Interactúa con chatbots y un contestador IA.                 |    ✅   |
| 🔍 **Búsquedas al Instante**    | Busca en Google, Wikipedia y más sin salir de WhatsApp.       |    ✅   |
| 👁️ **Sub-bots (Kamui)**        | Cada usuario puede vincular su propio sub-bot ("clon").      |    ✅   |

---

## 💬 Contacto

<p align="center">
  <a href="https://wa.me/18092192504">
    <img src="https://img.shields.io/badge/Contacto%20del%20Owner-FF5722?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Contacto">
  </a>
</p>

---

## 📜 Créditos y licencia

Este proyecto se basa en un bot de WhatsApp Multi Device de código abierto (Baileys) publicado bajo licencia **MIT**. Se conservan los avisos de copyright originales en [`LICENSE.txt`](./LICENSE.txt), tal como exige la licencia.

**Personalización, identidad y desarrollo de ObitoBot-MD:** José Esteban.

**`¡Gracias por elegir ObitoBot-MD!`** 👁️
