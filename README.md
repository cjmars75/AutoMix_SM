# AI Auto Audio Mixer SM (`AutoMix SM`)

**AI Auto Audio Mixer SM** — безкоштовний професійний набір аудіоплагінів (`AUv2`, `VST3`, `Standalone`) для **macOS** та **Windows** із детермінованим MIR-аналізатором доріжок у реальному часі, міжтрековим координатором сесії (`Global Learn`) та модульним канальним процесором.

> ⚠️ **Важлива примітка щодо зведення / Important Mixing Note:**  
> Режими сканування й автоміксу (`TRACK LEARN` / `GLOBAL LEARN`) створені як **початковий орієнтир для прискорення роботи**, а не фінальна звукова картина — звукорежисер завжди має прослуховувати мікс і докручувати параметри вручну. Не зловживайте просторовими обробками (`Reverb`, `Delay`, `Spreader` / псевдостерео), щоб мікс не потрапив у протифазу, і **завжди перевіряйте мікс у монорежимі** (`MONO`).  
> *(`TRACK LEARN` / `GLOBAL LEARN` provide a fast starting-point orientation, not a final mix. Always listen critically and fine-tune by ear, avoid overusing spatial FX to prevent phase cancellation, and always check your mix in `MONO`.)*

**Author / Автор:** Serhii Makarenko  
**Plugin Manufacturer Menu in DAW:** `AutoMix SM`  
**Platforms / Платформи:**
* **macOS 13.0+** — Universal Binary (Apple Silicon `arm64` + Intel `x86_64`): `AUv2`, `VST3`, `Standalone (.app)`
* **Windows 10 / 11 (x64)** — `VST3`, `Standalone (.exe)`

**Distribution / Поширення:** Closed-Source Freeware — див. [LICENSE.md](LICENSE.md) *(безкоштовно для комерційного й некомерційного зведення та мастерингу без роялті)*.

---

## 📦 Плагіни у комплекті / Included Plugins (10 Modules)

| Plugin Name in DAW | Purpose / Призначення |
| :--- | :--- |
| **AutoMix SM Strip** | Гнучкий модульний Channel Strip v2.0: до **9 слотів** (`Gate`, `DeEsser`, `EQ`, `Comp`, `Duck`, `Exciter`, `Spreader`, `Delay`, `Reverb`) з динамічним додаванням **`+ ADD`** / видаленням **`×`** і автопідбором ланцюга під жанр, роль та войсовери |
| **AutoMix Gate** | Шумопоглинач із бічним фільтром (`SC HPF/LPF`), гістерезисом, плавним діапазоном (`Soft Floor Range`) та живим індикатором стану (`OPEN/HOLD/SHUT`) |
| **AutoMix DeEsser** | Двосмуговий (`Split-Band`) та широкосмуговий (`Wideband`) деесер із прослуховуванням сибілянтів (`LISTEN S`) та живим метром придушення |
| **AutoMix EQ** | 4-смуговий параметричний еквалайзер + HP/LP із 3 режимами: **Standard** (Zero-Latency), **Dynamic EQ**, **Phase** (Linear-Phase FIR + фазова ротація `-180°..+180°`) |
| **AutoMix Comp** | Компресор із кубічним м’яким коліном (Hermite Soft-Knee), Auto-Release, детектором Peak/RMS, Auto-Makeup, регулятором Mix (NY Parallel) та графіком кривої |
| **AutoMix Duck** | Прецизійний PPQ ритмічний дакер (синхронізація з сіткою DAW, 4 типи кривих: Linear / Exponential / S-Curve / Logarithmic, Tension, Hold, Phase) |
| **AutoMix Exciter** | Фазово-вирівняний двосмуговий гармонійний сатуратор (`Lo-Contour` теплих гармонік низу + кришталевий `Air` верху + `Phase Contour`) |
| **AutoMix Spreader** | Професійний стереорозширювач і гнучке **псевдостерео** (`Core Width 0..250%`, `HF Air Width`, **4 типи псевдостерео**: `All-Pass Phase Split`, `Haas Micro-Delay`, `Comb Decorrelator`, `Air Sheen Spread`, `Pan`, `Bass Mono`, векторскоп Ліссажу + корелятор фази) |
| **AutoMix Delay** | Стрічковий дробовий дилей із BPM-синхронізацією, Ping-Pong, фільтрами HP/LP зворотного зв’язку, Tape Drive та перемикачем **Blend / Total Wet** |
| **AutoMix Reverb** | Алгоритмічний FDN-ревербератор із 3-смуговим еквалайзером хвоста (**Wet Low / Mid / High EQ**), темп-синхронізацією Pre-Delay (`1/64`), модуляцією та **Blend / Total Wet** |

---

## 📚 Керівництва користувача / User Guides
* 🇺🇦 **Повна інструкція користувача (Українською):** [docs/USER_GUIDE_UK.md](docs/USER_GUIDE_UK.md)
* 🇬🇧 **Complete User Guide (English):** [docs/USER_GUIDE_EN.md](docs/USER_GUIDE_EN.md)
* 📜 **Ліцензійна угода та походження алгоритмів / EULA & Algorithm Provenance:** [LICENSE.md](LICENSE.md)

---

## 🚀 Завантаження та встановлення / Download & Installation

Завантажте актуальний інсталятор / архів для вашої ОС на вкладці **[Releases](../../releases)**:

### 🍎 macOS (`AutoMix_SM_v*_macOS_Universal.dmg`)
1. Відкрийте `.dmg` образ і перетягніть:
   * файли `*.component` із папки **`AU (Components)`** → у **`Drop Plugins Here -> Components`** (`/Library/Audio/Plug-Ins/Components/`) для Logic Pro / GarageBand;
   * файли `*.vst3` із папки **`VST3`** → у **`Drop Plugins Here -> VST3`** (`/Library/Audio/Plug-Ins/VST3/`) для Reaper / Cubase / Ableton Live / Studio One;
   * програми `*.app` із папки **`Standalone`** → у **`Applications`** (за бажанням).
2. Якщо macOS показує попередження Gatekeeper на файли з інтернету (*«developer cannot be verified»*), зніміть карантин у Terminal:
   ```bash
   xattr -dr com.apple.quarantine /Library/Audio/Plug-Ins/Components/AutoMix*.component
   xattr -dr com.apple.quarantine /Library/Audio/Plug-Ins/VST3/AutoMix*.vst3
   ```
3. Перезапустіть DAW (у Logic Pro: **Settings → Plug-In Manager → Reset & Rescan Selection**). У меню виробників шукайте папку **`AutoMix SM`**.

### 🪟 Windows x64 (`AutoMix_SM_v*_Windows_x64.zip`)
1. Розпакуйте архів `.zip`.
2. Скопіюйте всі папки **`*.vst3`** із `VST3\` у системну директорію VST3:
   ```text
   C:\Program Files\Common Files\VST3\
   ```
3. За бажанням запускайте автономні застосунки `*.exe` із папки `Standalone\`.
4. Перескануйте плагіни у вашій DAW (Reaper, Cubase, FL Studio, Studio One, Ableton Live) — усі 10 модулів з’являться у групі **`AutoMix SM`**.

---

*VST is a trademark of Steinberg Media Technologies GmbH.*  
*Audio Unit (AUv2) is a technology of Apple Inc.*
