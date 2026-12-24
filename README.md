<h1 align="center">S.T.A.L.K.E.R. OGSR — PlayStation Vita Edition</h1>

<p align="center">
  <b>Нативный порт движка OGSR («S.T.A.L.K.E.R.: Тень Чернобыля») на PlayStation Vita</b><br>
  32-bit ARMv7 Cortex-A9 NEON · vitaGL Hardware Renderer · OpenAL Soft · LuaJIT 2.1 · RmlUi
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-PS%20Vita%20ARMv7%20NEON-003791?style=flat-square" alt="PS Vita ARMv7">
  <img src="https://img.shields.io/badge/Renderer-vitaGL%20Forward%20960x544-1E88E5?style=flat-square" alt="vitaGL">
  <img src="https://img.shields.io/badge/SDK-VitaSDK-2E7D32?style=flat-square" alt="VitaSDK">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++20">
  <img src="https://img.shields.io/badge/status-Alpha%204.2%20(3D%20Verified)-brightgreen?style=flat-square" alt="Alpha 4.2">
</p>

<p align="center">
  <a href="https://github.com/Tsifrokayf"><img src="https://img.shields.io/badge/автор-Tsifrokayf-181717?style=flat-square&logo=github&logoColor=white" alt="Author: Tsifrokayf"></a>
  <a href="https://github.com/Tsifrokayf/STALKER-OGSR-Vita/releases"><img src="https://img.shields.io/badge/Скачать-STALKER--OGSR--Vita--Tsifrokayf.vpk-F57C00?style=flat-square" alt="Download VPK"></a>
</p>

<p align="center">
  <a href="#русский"><b>Русский</b></a> · <a href="#установка-vpk"><b>Установка VPK</b></a> · <a href="#управление"><b>Управление</b></a> · <a href="#сборка-из-исходников"><b>Сборка</b></a> · <a href="#english"><b>English</b></a>
</p>

---

## Русский

**S.T.A.L.K.E.R. OGSR — PlayStation Vita Edition** — нативный порт движка **OGSR** («S.T.A.L.K.E.R.: Тень Чернобыля») для **PlayStation Vita** (HENkaku / Ensō) и эмулятора **Vita3K**.

Подробный список изменений, консольные команды графики и технические детали — в [README_VITA.md](README_VITA.md).

> Другие порты этой серии:
> - **Android / macOS / iOS / Linux / Switch / Windows (Vulkan 1.3):** [Tsifrokayf/STALKER-OGSR-Multiplatform](https://github.com/Tsifrokayf/STALKER-OGSR-Multiplatform)
> - **PlayStation 3 (Cell PPU + RSX 720p, `.pkg`):** [Tsifrokayf/STALKER-OGSR-PS3](https://github.com/Tsifrokayf/STALKER-OGSR-PS3)

### Ключевые особенности (Alpha 4.2)

| Подсистема | Реализация для PlayStation Vita |
|---|---|
| **Рендерер `xrRenderVitaGL`** | Аппаратный форвардный рендер под `SGX543MP4+` (`960×544`): нативный **2048×2048 террейн** + аппаратный слой микро-детализации `detail_grnd_grass` на `GL_TEXTURE1`, запечённые лайтмапы X-Ray, живой DDS-кубмап скайбокс, деревья (`OGF_TREEDEF2`), вода/стёкла, динамический свет от солнца/костров/ламп/фонарика |
| **Оптимизации под реальные 444 МГц** | Секторно-портальная отсечка динамики (в бункере `dyn: 63 → 15`, `DC: 133 → 57`, `TRI: 92K → 34K`), VBO/IBO в CDRAM для динамики (`VitaMeshBlob`), 3-уровневые SWI LOD (`<35 м` / `35–65 м` / `>65 м`), сортировка статики по стейтам, дистанционный 1-костный скиннинг (>22 м) и троттлинг костей (>45 м) |
| **Память 512 МБ (`ATTRIBUTE2=12`)** | Авто-проба CDRAM (`VRAM=92 МБ + RAM=12 МБ`), раздельные VBO `level.geom` (32 Б для лайтмапов / 24 Б для земли и деревьев: `VB=31.6 МБ`, `IB=18.4 МБ`), **16-метровые тайлы CDB** (макс. тайл 0.53 МБ, радиус 64 м, без фрагментации кучи `newlib`) |
| **Потокобезопасность и стабильность** | Отложенная загрузка текстур в главный GL-поток (`IsGLThread()` + `FlushPendingUploads()`) — устранены вылеты при фоновом спавне НПС/мутантов на улице и выходе из Деревни новичков; исправлены сталкеры у костра (`Bone_GetAnimPos`) и пробой подземных секторов |
| **Интерфейс, звук и управление** | Интерфейс **RmlUi**, звук **OpenAL Soft**, живой скелетный скиннинг 1W–4W (`CVitaKinematics`, внешние `.omf`), полная раскладка под кнопки/стики/сенсор PS Vita |
| **Проверено в живом тесте (Vita3K)** | Загрузка полной 5.6 ГБ «Тени Чернобыля» (Кордон: 11 538 визуалов, 24 сектора, 69 порталов, Сидорович и Деревня новичков), **2000+ кадров подряд без ошибок GL (`glErr=0x0`)**, 42–63 FPS на Vita3K ПК и ускорение `submit` в 3× на мобильном Vita3K |

---

### Установка VPK

> Требуется ваша легальная копия **«S.T.A.L.K.E.R.: Тень Чернобыля» (1.0006)**. Игровые файлы в репозитории не распространяются.

1. Скачайте **`STALKER-OGSR-Vita-Tsifrokayf.vpk`** из [Releases](https://github.com/Tsifrokayf/STALKER-OGSR-Vita/releases) и установите через **VitaShell** (нужны HENkaku / Ensō + `kubridge` / `libshacccg.suprx` в `ur0:data/`) или **Vita3K**.
2. Создайте папку на карте памяти:
   ```text
   ux0:data/stalker_ogsr/
   ```
3. Скопируйте туда файлы «S.T.A.L.K.E.R.: Тень Чернобыля» (1.0006):
   - Архивы `gamedata.db0` … `gamedata.dbd`
   - Папку `gamedata/` (при наличии правок/ресурсов OGSR)
   - Файл `fsgame.ltx` скопируется из `app0:` автоматически при первом запуске.
4. Запустите **S.T.A.L.K.E.R. OGSR** из LiveArea! Логи пишутся в `ux0:data/stalker_ogsr/stderr.log` и `_appdata_/logs/`.

---

### Управление

- **Левый стик:** движение (`WASD`)
- **Правый стик:** обзор камеры / курсор в меню
- **R / L:** огонь / прицеливание
- **Крест (×) / Круг (○) / Треугольник (△) / Квадрат (□):** прыжок / присед / использовать-говорить / перезарядка
- **Крестовина (D-Pad):** быстрые слоты F1–F4 / навигация в меню
- **Start / Select:** пауза (удержание: быстрое сохранение) / инвентарь (удержание: КПК)

Тонкая настройка графики и дальности — через консольные переменные `r_vita_*` в `user.ltx` (полная таблица в [README_VITA.md](README_VITA.md)).

---

### Сборка из исходников

Требуется **VitaSDK** (`vitaGL`, `openal-soft`, `luajit`), `cmake`, `ninja`:

```bash
export VITASDK=/usr/local/vitasdk
vdpm refresh 2026.08
vdpm install vitaGL openal-soft luajit
bash scripts/build_vita.sh
```

Готовый `.vpk` сохраняется в `dist/STALKER-OGSR-Vita-Tsifrokayf.vpk`. Также доступен готовый CI-файл [ci/build-vita.yml](ci/build-vita.yml).

---

## English

**S.T.A.L.K.E.R. OGSR — PlayStation Vita Edition** is a native port of the **OGSR Engine** (*S.T.A.L.K.E.R.: Shadow of Chernobyl*) for **Sony PlayStation Vita** (32-bit ARMv7 Cortex-A9 NEON + `vitaGL` + OpenAL Soft + LuaJIT 2.1).

### Highlights (Alpha 4.2)

- **Native `xrRenderVitaGL` Renderer (`960×544`):** full **2048×2048 terrain** + hardware tiled detail layer on `GL_TEXTURE1`, baked X-Ray lightmaps, weather skyboxes, trees (`OGF_TREEDEF2`), dynamic lighting, sector/portal culling for dynamic objects, 3-tier SWI LODs, and dynamic VBO/IBO mesh caching in CDRAM.
- **512 MB Vita Memory & Stability:** auto-probed CDRAM (`ATTRIBUTE2=12`), thread-safe deferred `vitaGL` texture uploads (`IsGLThread()` + `FlushPendingUploads()`), **16 m tiled CDB** collision streaming (eliminating `newlib` heap fragmentation when leaving Rookie Village), and skeletal skinning (`CVitaKinematics` + external `.omf`).
- **Quick Start:** install `STALKER-OGSR-Vita-Tsifrokayf.vpk` from [Releases](https://github.com/Tsifrokayf/STALKER-OGSR-Vita/releases), copy your legal *Shadow of Chernobyl (1.0006)* `gamedata.db*` archives into `ux0:data/stalker_ogsr/`, and launch from LiveArea. Full technical guide: [README_VITA.md](README_VITA.md).

---

### Автор и благодарности / Author & Credits

- **Автор порта / Port Author:** **Tsifrokayf**
- **Благодарности / Credits:** [babasha](https://github.com/babasha), [lesad710](https://github.com/lesad710), [OGSR Engine Team](https://github.com/OGSR/OGSR-Engine), [OpenXRay](https://github.com/OpenXRay/xray-16), [RmlUi](https://github.com/mikke89/RmlUi) и сообществу **VitaSDK / vitaGL**.
- **Лицензия / License:** основано на исходниках X-Ray (GSC Game World), распространяется по [LICENSE.md](LICENSE.md) (**только некоммерческое использование / non-commercial use only**). Ресурсы игры в репозитории не содержатся.
