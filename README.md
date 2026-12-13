<div align="center">

<a href="https://github.com/sh-1m-0?tab=repositories"><img src="assets/banner-qr-sm.svg" alt="sh-1m-0 Lavender Profile Banner" width="100%" /></a>

<br/>

<p>
  <a href="https://github.com/sh-1m-0/wow-prime-elvui"><img src="assets/btn-elvui-16.svg" height="42" alt="ElvUI 16.04" /></a>
  <a href="https://github.com/sh-1m-0/PrimePlus"><img src="assets/btn-primeplus.svg" height="42" alt="PrimePlus" /></a>
  <a href="https://t.me/wow_prime_elvui_updates"><img src="assets/btn-tg-updates.svg" height="42" alt="ТГК с обновлениями" /></a>
  <a href="https://t.me/+dCYlEBtl03g1NTUy"><img src="assets/btn-tg-chat.svg" height="42" alt="Группа Telegram" /></a>
  <a href="https://t.me/fckcracker"><img src="assets/btn-telegram.svg" height="42" alt="Telegram @fckcracker" /></a>
</p>

<img src="assets/terminal-v3.svg" alt="sh-1m-0 live terminal telemetry" width="100%" />

<img src="assets/divider-live.svg" alt="" width="620" />

</div>

### `// 01. PROJECTS & COMMUNITY`

<table>
<tr>
<td width="50%" valign="top">

#### `✦` [WoW Prime ElvUI 16.04 (3.3.5a)](https://github.com/sh-1m-0/wow-prime-elvui)

[![Release](https://img.shields.io/github/v/release/sh-1m-0/wow-prime-elvui?style=flat-square&color=937cc4&labelColor=0e0b16&label=ver)](https://github.com/sh-1m-0/wow-prime-elvui/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/sh-1m-0/wow-prime-elvui/total?style=flat-square&color=5c4a87&labelColor=0e0b16&label=dl)](https://github.com/sh-1m-0/wow-prime-elvui/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/sh-1m-0/wow-prime-elvui/release.yml?style=flat-square&color=5c4a87&labelColor=0e0b16&label=ci)](https://github.com/sh-1m-0/wow-prime-elvui/actions)

Адаптированная сборка **ElvUI 16.04** под проект **WoW Prime** (`wow-prime.ru`): **15 модулей** в одном пакете, современное меню `/ec`, импорт профилей с Wago.io (`!E1!`/`!E2!`), 3-колоночные таланты, новая книга заклинаний, фильтры поиска и скины WoW Prime. Готовые архивы **`.zip` и `.7z`** собираются автоматически.

`›` **[Скачать ZIP / 7z](https://github.com/sh-1m-0/wow-prime-elvui/releases/latest)** &nbsp;·&nbsp; [Репозиторий](https://github.com/sh-1m-0/wow-prime-elvui)

</td>
<td width="50%" valign="top">

#### `✦` [PrimePlus (3.3.5a)](https://github.com/sh-1m-0/PrimePlus)

[![Release](https://img.shields.io/github/v/release/sh-1m-0/PrimePlus?style=flat-square&color=937cc4&labelColor=0e0b16&label=ver)](https://github.com/sh-1m-0/PrimePlus/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/sh-1m-0/PrimePlus/total?style=flat-square&color=5c4a87&labelColor=0e0b16&label=dl)](https://github.com/sh-1m-0/PrimePlus/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/sh-1m-0/PrimePlus/release.yml?style=flat-square&color=5c4a87&labelColor=0e0b16&label=ci)](https://github.com/sh-1m-0/PrimePlus/actions)

Модульный аддон утилит для **WoW Prime** (`/pp`): блокировка предметов от удаления, продажи, распыления и расщепления, автопропуск роликов и диалогов боссов, автовозврат экипировки после 100% поглощения, продвинутый блокнот с вкладками и голосовое управление через `PrimeVoice`.

`›` **[Скачать ZIP / 7z](https://github.com/sh-1m-0/PrimePlus/releases/latest)** &nbsp;·&nbsp; [Репозиторий](https://github.com/sh-1m-0/PrimePlus)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### `✦` [Telegram · Обновления ElvUI и чат](https://t.me/wow_prime_elvui_updates)

[![Updates](https://img.shields.io/badge/канал-обновления_ElvUI-937cc4?style=flat-square&labelColor=0e0b16&logo=telegram&logoColor=c4b5fd)](https://t.me/wow_prime_elvui_updates)
[![Chat](https://img.shields.io/badge/группа-обсуждение-5c4a87?style=flat-square&labelColor=0e0b16&logo=telegram&logoColor=c4b5fd)](https://t.me/+dCYlEBtl03g1NTUy)
[![Contact](https://img.shields.io/badge/dm-@fckcracker-5c4a87?style=flat-square&labelColor=0e0b16)](https://t.me/fckcracker)

Анонсы свежих сборок ElvUI и патчноуты — в [**канале обновлений**](https://t.me/wow_prime_elvui_updates), помощь по настройке и баг-репорты — в [**общей группе**](https://t.me/+dCYlEBtl03g1NTUy), по личным вопросам — [**@fckcracker**](https://t.me/fckcracker).

</td>
</tr>
</table>

<div align="center">
<img src="assets/divider-live.svg" alt="" width="500" />
</div>

### `// 02. DOSSIER & MODULES`

<details>
<summary><strong><code>›</code> cat /etc/shimo/modules.conf — состав сборки WoW Prime ElvUI (15 модулей)</strong></summary>

<br/>

| № | Модуль | Назначение |
| --- | --- | --- |
| **`01`** | `ElvUI` | Основное ядро интерфейса, импорт `!E1!`/`!E2!` и адаптация под WoW Prime (3.3.5a) |
| **`02`** | `ElvUI_OptionsUI` | Современное меню графических настроек (`/ec` / `/elvui`) с живым поиском |
| **`03`** | `ElvUI_AddOnSkins` | Скины для сторонних аддонов под единый стиль ElvUI |
| **`04`** | `ElvUI_CustomPanels` | Кастомные графические панели, подложки и рамки для интерфейса |
| **`05`** | `ElvUI_CustomTags` | Дополнительные пользовательские теги для рамок юнитов и неймплейтов |
| **`06`** | `ElvUI_CustomTweaks` | Коллекция дополнительных твиков и тонких настроек |
| **`07`** | `ElvUI_DataTextColors` | Настройка цветов текста в инфо-панелях (DataTexts) |
| **`08`** | `ElvUI_DmgAtNameplates` | Отображение цифр урона и исцеления прямо на неймплейтах |
| **`09`** | `ElvUI_DTBars2` | Дополнительные панели инфо-текстов |
| **`10`** | `ElvUI_Enhanced` | Расширенные функции и удобства ElvUI |
| **`11`** | `ElvUI_EnhancedFriendsList` | Расширенный и гибко настраиваемый список друзей |
| **`12`** | `ElvUI_ExtraActionBars` | 4 дополнительные панели команд (Action Bars) |
| **`13`** | `ElvUI_RaidMarkers` | Компактная панель рейдовых меток |
| **`14`** | `ElvUI_SwingBar` | Полоса таймера автоатаки (белых ударов) |
| **`15`** | `ElvUI_VisualProcs` | Визуальная подсветка проков вокруг персонажа (Cataclysm style) |

</details>

<details>
<summary><strong><code>›</code> cat /etc/shimo/install.txt — быстрая установка сборки</strong></summary>

<br/>

1. Скачайте свежий архив `.zip` или `.7z` на странице [**Releases**](https://github.com/sh-1m-0/wow-prime-elvui/releases/latest).
2. *(Необязательно)* Удалите старые папки `ElvUI*` из `Interface\AddOns\`.
3. Распакуйте содержимое архива прямо в `Interface\AddOns\`.

</details>

<br/>

| Слой | Стек |
| --- | --- |
| **`01` Клиент** | `Lua 5.1` (`Interface 30300`), Blizzard FrameXML, `ElvUI 16.04` (WoW Prime 3.3.5a) |
| **`02` Инструменты** | `Git`, `GitHub Actions` (автосборка `.zip` / `.7z` релизов), `Python` |
| **`03` Связь** | [**ТГК обновлений**](https://t.me/wow_prime_elvui_updates) · [**Группа ТГ**](https://t.me/+dCYlEBtl03g1NTUy) · [**@fckcracker**](https://t.me/fckcracker) · [![Followers](https://img.shields.io/github/followers/sh-1m-0?style=flat-square&color=5c4a87&labelColor=0e0b16&label=followers)](https://github.com/sh-1m-0) |

<br/>

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=sh-1m-0&show_icons=true&locale=ru&bg_color=0c0914&title_color=c4b5fd&icon_color=937cc4&text_color=d8ccf2&border_color=4c3b73&border_radius=8" alt="GitHub Stats" />
<img height="165" src="https://streak-stats.demolab.com/?user=sh-1m-0&locale=ru&background=0c0914&border=4c3b73&border_radius=8&stroke=3d2f61&ring=937cc4&fire=c4b5fd&currStreakNum=f5f3ff&sideNums=f5f3ff&currStreakLabel=c4b5fd&sideLabels=d8ccf2&dates=8b73bd" alt="GitHub Streak" />

<br/><br/>

<img src="assets/divider-live.svg" alt="" width="500" />

</div>

### `// 03. TELEGRAM QR`

<div align="center">

<p>
  <a href="https://t.me/wow_prime_elvui_updates"><img src="assets/qr-updates.svg" width="260" alt="QR — ТГК обновлений @wow_prime_elvui_updates" /></a>
  &nbsp;&nbsp;
  <a href="https://t.me/+dCYlEBtl03g1NTUy"><img src="assets/qr-group.svg" width="260" alt="QR — Группа Telegram" /></a>
  &nbsp;&nbsp;
  <a href="https://t.me/fckcracker"><img src="assets/qr-dm.svg" width="260" alt="QR — Личка @fckcracker" /></a>
</p>

<br/>

<img src="assets/divider-live.svg" alt="" width="400" />

<br/>

<sub>✦ <strong>sh-1m-0</strong> · <a href="https://t.me/wow_prime_elvui_updates"><strong>ТГК обновлений</strong></a> · <a href="https://t.me/+dCYlEBtl03g1NTUy"><strong>Группа ТГ</strong></a> · <a href="https://t.me/fckcracker"><strong>@fckcracker</strong></a> ✦</sub>

</div>
