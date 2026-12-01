<!-- Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:023e8a,100:00b4d8&height=200&section=header&text=Felipe%20Ramos&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Data%20Center%20%E2%80%A2%20Ci%C3%AAncia%20da%20Computa%C3%A7%C3%A3o%20%E2%80%A2%20IoT&descSize=18&descAlignY=58&animation=fadeIn" width="100%" alt="Felipe Ramos"/>
</p>

<p align="center">
  <a href="https://github.com/Framos44">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=00D4FF&center=true&vCenter=true&width=620&lines=%24+whoami+%E2%86%92+felipe-ramos;Estudante+de+Ci%C3%AAncia+da+Computa%C3%A7%C3%A3o+%F0%9F%8E%93;Construindo+coisas+com+ESP32+%E2%9A%A1" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/felipe-domingos-ramos-2745692a8">
    <img src="https://img.shields.io/badge/LinkedIn-Felipe%20Ramos-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <img src="https://img.shields.io/badge/Ribeir%C3%A3o%20Preto-SP-00b4d8?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Ribeirão Preto - SP"/></p>

---

### `> cat sobre-mim.yaml`

```yaml
nome:        Felipe Ramos
local:       Ribeirão Preto, SP 🇧🇷
trabalho:    Data Center
formação:    Ciência da Computação (em andamento)
interesses:  [infraestrutura, IoT, sistemas embarcados, web]
projetos:    pessoais + faculdade
lema:        "Consistência transforma pequenas ações em grandes resultados ao longo do tempo."
```

---

### `> ./projeto-destaque --name SIMAEP`

<table>
  <tr>
    <td width="45%" align="center">
      <a href="https://github.com/Framos44/esp32-classroom-monitor">
        <img src="https://raw.githubusercontent.com/Framos44/esp32-classroom-monitor/HEAD/modelo3D/image.png" alt="Caixa 3D do SIMAEP" width="100%"/>
      </a>
      <sub><i>Caixa do protótipo modelada em 3D</i></sub>
    </td>
    <td width="55%">
      <h3>
        <a href="https://github.com/Framos44/esp32-classroom-monitor">🌡️ ESP32 Classroom Monitor</a>
      </h3>
      <p>
        Monitor ambiental para salas de aula que mede <b>temperatura, umidade, luz, ruído e qualidade do ar</b>,
        com foco no <b>conforto sensorial dos alunos</b>, inclusive dos que têm sensibilidades sensoriais.
      </p>
      <p>
        ✅ Sensores + display LCD 20x4<br/>
        ✅ Alertas com LEDs e buzzer, botões de power e mute<br/>
        ✅ Envio por Wi-Fi (HTTP POST) para backend PHP + MySQL<br/>
        ✅ Dashboard web com leituras em tempo real<br/>
        ✅ Caixa modelada em 3D e site institucional<br/>
        🚧 Migração para hardware físico
      </p>
      <p>
        <img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
        <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
        <img src="https://img.shields.io/badge/PlatformIO-F5822A?style=flat-square&logo=platformio&logoColor=white"/>
        <img src="https://img.shields.io/badge/Wokwi-2E2E2E?style=flat-square"/>
        <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white"/>
        <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
      </p>
    </td>
  </tr>
</table>

```text
 ┌───────────────────┐                ┌──────────────────────┐
 │ DHT22 · LDR       │                │ LCD 20x4 · LEDs      │
 │ MQ2   · Som       │───▶  ESP32 ───▶│ Buzzer               │
 └───────────────────┘        │       └──────────────────────┘
                              │ Wi-Fi · HTTP POST
                              ▼
                    ┌───────────────────┐      ┌──────────────────┐
                    │   PHP + MySQL     │─────▶│  Dashboard web   │
                    └───────────────────┘      └──────────────────┘
```

---

### `> ls ~/projetos`

| Projeto | O que é | Stack |
|---|---|---|
| 🦴 **Anatomia 3D** <sub>🔒 privado</sub> | Atlas 3D interativo de ossos e músculos (322 estruturas), com quiz em que você clica na estrutura certa no modelo | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![three.js](https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white) ![WebGL](https://img.shields.io/badge/WebGL-990000?style=flat-square&logo=webgl&logoColor=white) |
| 🐾 [**PetMatch AI**](https://github.com/Framos44/petfinder) | App web que ajuda a reencontrar animais perdidos comparando fotos com o modelo de IA **CLIP** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) |
| ♻️ [**EcoRP**](https://github.com/Framos44/EcoRP) | App mobile para agendar a coleta de lixo eletrônico e mapear ecopontos com GPS e mapa | ![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| 🎓 [**Retrovados**](https://github.com/Framos44/Retrovados) | Jogo de plataforma 2D em que você coleta notas (A a F) para passar de semestre, desenhado só com primitivas OpenGL | ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![OpenGL](https://img.shields.io/badge/OpenGL-5586A4?style=flat-square&logo=opengl&logoColor=white) |
| 📐 [**Projeto Integrador**](https://github.com/Framos44/Projeto-Integrador) | Plataforma para estudar equações de 1º a 3º grau, com exercícios por nível, calculadora e ranking | ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |

---

### `> stack --list`

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,arduino,python,php,js,ts,react,nodejs,html,css,mysql,postgres&theme=dark" alt="Linguagens"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=linux,windows,git,github,vscode&theme=dark" alt="Ferramentas"/>
</p>

---

### `> status --github`

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Framos44&theme=tokyonight&hide_border=true&background=0d1117&ring=00b4d8&fire=00d4ff&currStreakLabel=00d4ff&locale=pt_BR" alt="GitHub Streak"/>
</p>

<!-- A cobrinha aparece depois que a Action "snake" rodar pela primeira vez -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Framos44/Framos44/output/github-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Framos44/Framos44/output/github-snake.svg"/>
  <img alt="Cobrinha comendo as contribuições" src="https://raw.githubusercontent.com/Framos44/Framos44/output/github-snake.svg"/>
</picture>

<!-- Rodapé -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00b4d8,50:023e8a,100:0d1117&height=110&section=footer" width="100%" alt=""/>
</p>
