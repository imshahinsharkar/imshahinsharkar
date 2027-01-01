<div align="center">

<!-- Animated Waving Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1120,50:1E293B,100:38BDF8&height=200&section=header&text=Shahin%20Sharkar&fontSize=48&fontColor=F8FAFC&animation=fadeIn&fontAlignY=38&desc=Systems%20Tinkering%20%E2%80%A2%20Graphics%20Bring-Up%20%E2%80%A2%20Android%20Dev&descAlignY=62&descSize=16" width="100%" alt="Header Banner" />

<!-- Subtle Dynamic Typing Line -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3000&pause=1200&color=38BDF8&center=true&vCenter=true&width=680&lines=Currently+deep+in+AMDMacGPU+kernel+%26+display+bring-up;Bridging+Metal%2C+Vulkan%2C+and+Darwin+libdrm;Building+Android+tools+%26+studying+for+my+B.A.;Breaking+things+carefully+so+I+learn+how+they+work" alt="Typing SVG" />
</a>

<br/>

<p>
  <img src="https://komarev.com/ghpvc/?username=imshahinsharkar&label=VISITS&color=0EA5E9&style=flat-square" alt="Profile Views" />
  <a href="https://t.me/jack_is_noob" target="_blank">
    <img src="https://img.shields.io/badge/Telegram-@Sharkar69-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram" />
  </a>
  <a href="https://instagram.com/_jack__insta_" target="_blank">
    <img src="https://img.shields.io/badge/Instagram-_jack__insta_-E4405F?style=flat-square&logo=instagram&logoColor=white" alt="Instagram" />
  </a>
  <a href="https://sourceforge.net/projects/jack-the-ripper/files/latest/download" target="_blank">
    <img src="https://img.shields.io/sourceforge/dt/jack-the-ripper.svg?style=flat-square&color=38BDF8&label=SourceForge%20Downloads" alt="SourceForge Downloads" />
  </a>
</p>

</div>

---

### Hey, I'm Shahin Sharkar 👋

Most of my time goes into poking at hardware registers, writing glue code that probably shouldn't exist, and figuring out how modern GPUs actually talk to macOS. Right now, I'm pouring most of my energy into **AMDMacGPU**—getting AMD graphics acceleration working cleanly on Darwin via custom KEXTs, display pipelines, and a Metal-to-Vulkan bridge.

Outside of kernel panics and shader traces, I'm pursuing a **Bachelor of Arts**, tinkering with **Android development**, and keeping my workflow lightweight. I learn best by building things that are slightly out of my comfort zone and debugging them until they click.

If you're into low-level graphics, Hackintosh internals, or just want to swap notes (or a good joke), reach out on Telegram.

---

### What I'm Building Right Now

<details open>
<summary><b>AMDMacGPU — Architecture & Current Focus</b></summary>

<br/>

| Subsystem | Components | What's Actually Happening |
| :--- | :--- | :--- |
| **Kernel Bring-Up** | `AMDGPUBringup.kext` | IP discovery, SMN/PSP/SMU probes, VRAM/GART allocation, PM4 command rings, and fence signaling. |
| **Display Engine** | `AMDMacGPUFB.kext` | DCN probing, AUX/I2C EDID parsing, HUBP0 page-flips, CRTC timing, hardware cursor, and VBlank hooks. |
| **Userspace & Shim** | `amdgpu-probe`, `libdrm` | Register diff tooling, Darwin `libdrm` compatibility layer, and `kSelectorGetIpBlocks` / `SubmitCs` paths. |
| **Shaders & API** | `AMDMacGPUMetal.bundle`, Mesa RADV | Metal-to-Vulkan translation, AIR-to-SPIR-V test harness, Meson cross-builds, and CI verification. |

</details>

---

### Everyday Stack

<div align="center">

| Domain | Tools & Languages |
| :--- | :--- |
| **Graphics & Systems** | `C++` · `Rust` · `macOS IOKit / KEXT` · `Vulkan` · `Metal` · `Meson` |
| **Mobile & Tooling** | `Android` · `Git` · `GitHub Actions` · `Linux` · `SSH` |

</div>

---

### Featured Work

<div align="center">

<a href="https://github.com/imshahinsharkar/AMDMacGPU">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=imshahinsharkar&repo=AMDMacGPU&theme=nord&hide_border=true&bg_color=0B1120&title_color=38BDF8&icon_color=0EA5E9" alt="AMDMacGPU Repository" />
</a>
<a href="https://github.com/imshahinsharkar/imshahinsharkar">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=imshahinsharkar&repo=imshahinsharkar&theme=nord&hide_border=true&bg_color=0B1120&title_color=38BDF8&icon_color=0EA5E9" alt="imshahinsharkar Repository" />
</a>

</div>

---

### Activity & Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=imshahinsharkar&count_private=true&show_icons=true&theme=nord&hide_border=true&bg_color=0B1120&title_color=38BDF8&icon_color=0EA5E9&ring_color=38BDF8" alt="GitHub Stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=imshahinsharkar&hide=css,java,html&theme=nord&layout=compact&hide_border=true&bg_color=0B1120&title_color=38BDF8" alt="Top Languages" />

<br/><br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=imshahinsharkar&theme=nord&hide_border=true&background=0B1120&ring=38BDF8&fire=0EA5E9&currStreakLabel=38BDF8" alt="GitHub Streak" />

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=imshahinsharkar&theme=react-dark&bg_color=0B1120&color=38BDF8&line=0EA5E9&point=F8FAFC&area=true&hide_border=true" width="100%" alt="Contribution Graph" />

</div>

---

<!-- Animated Footer Wave -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:38BDF8,50:1E293B,100:0B1120&height=110&section=footer" width="100%" alt="Footer Wave" />
  <sub>Built and broken by Shahin Sharkar · Always learning.</sub>
</div>
