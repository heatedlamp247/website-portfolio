<div align="center">

<a href="https://jareds-portfolio-website.vercel.app/"><picture><source media="(max-width: 600px)" srcset=".github/readme/title-mobile.svg"><img src=".github/readme/title.svg" width="100%" alt="Jared, computer engineering student. Click to visit my website."></picture></a>

[![Website](https://img.shields.io/badge/Website-Visit-E8102F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://jareds-portfolio-website.vercel.app/)
[![Releases](https://img.shields.io/badge/Releases-View-6A5ACD?style=for-the-badge&logo=github&logoColor=white)](https://github.com/heatedlamp247/website-portfolio/releases)
[![My GitHub profile](https://img.shields.io/badge/My_GitHub-Profile-1E3FE0?style=for-the-badge&logo=github&logoColor=white)](https://github.com/heatedlamp247)

</div>

<img src=".github/readme/divider.svg" width="100%" alt="">

# 🖥️ My Portfolio Website

My personal site is set up to have a **main window** act as the menu for the other "sections" with the relevant information as well as a music player 🎹 that also changes the background and theme of the whole website based on the song. 

<table>
  <tr>
    <td width="50%" valign="top">

**✨ Features**
- 🪟 Desktop-style windows: **About**, **Contact**, **Projects**, **Resume**
- 🎵 **Now Playing** widget with a playlist, shuffle, seek bar and volume
- 🎬 A background video for each song, synced to the music
- 🎨 **Theme colors pulled automatically** from the video playing behind the windows
- ✨ Floating particles and typewriter-style titles
- 📱 Responsive layout with a "rotate your phone" screen for mobile landscape
- ♿ Respects *reduced motion* settings and uses ARIA labels

</td>
    <td width="50%" valign="top">

**🛠️ How I Built It**
- 🎨 **Designed in Figma**: colors, fonts and components come from my own style guide
- 🧱 **Plain HTML, CSS & JavaScript**, no frameworks 
- 🐍 **Python test server** (`serve.py`) that supports skipping around in audio and video
- ⚡ **PowerShell scripts** (`add-song.ps1` / `remove-song.ps1`) to add or remove songs in one step (uses ffmpeg to prep videos)
- 🗂️ **PowerShell scripts** (`add-project.ps1` / `remove-project.ps1`) to add or remove projects in one step, in either the long-term or short-term row (the row re-aligns itself)
- 🔤 Font: [Sora](https://fonts.google.com/specimen/Sora)

</td>
  </tr>
</table>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)

<details>
<summary><b>▶️ Run it locally</b></summary>
<br>

```bash
py serve.py
```

Then open **http://localhost:8000**. To test on a phone on the same Wi-Fi, use `http://<your PC's IP>:8000`.

</details>

<img src=".github/readme/footer.svg" width="100%" alt="">
