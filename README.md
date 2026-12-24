# Crawfish Instruments

**Концепция проекта и резюме обсуждения — 24 декабря 2026 г.**

Автор проекта: Михаил Синицын. Документ предназначен для продолжения разработки в Codex. Это предварительный план, а не описание уже реализованных функций.

## 1. Цель и экосистема

Создать коллекцию лёгких виртуальных инструментов, семплеров, грануляторов, луперов и эффектов на основе открытых DSP-движков. Разрабатывать собственные интерфейсы в едином стиле, использовать инструменты внутри Crawfish Studio и выпускать самостоятельные плагины для других DAW, включая Logic Pro.

- [Crawfish Instruments](https://github.com/sinitsinmike/Crawfish-Instruments) — отдельный репозиторий инструментов и эффектов.
- [Crawfish DAW](https://github.com/sinitsinmike/Crawfish-DAW) — кроссплатформенная DAW.
- [Crawfish Studio Site](https://github.com/sinitsinmike/Crawfish-Studio-Site) — репозиторий сайта.
- [Сайт Crawfish Studio](https://sinitsinmike.github.io/Crawfish-Studio-Site/).

На момент проверки GitHub репозиторий Crawfish-Instruments публичный, ветка по умолчанию main, размер 0 КБ, лицензия не определена. Код ещё не добавлялся в рамках обсуждения.

## 2. M-VAVE FM-1: два направления

### Эмуляция оригинальных и альтернативных прошивок

- [fm1-emu](https://github.com/joakimeriksson/fm1-emu)
- [Браузерный эмулятор](https://joakimeriksson.github.io/fm1-emu/)
- [FM-1 — stevez0r](https://github.com/stevez0r/fm-1)
- [Felucca](https://github.com/hugelton/Felucca)

В обсуждении рассматривался эмулятор процессора JieLi AC791N с дисплеем 240×240, органами управления, MIDI, звуковым выходом, флеш-памятью и эмуляцией двух ядер. Предполагалась загрузка прошивок `.fwsc` без перекомпиляции. Упоминались AU, VST3, CLAP, Standalone, Web и реализация плагина на Rust с nih-plug и clap-wrapper. Сообщалось о проверке AU Validator и GarageBand. Эти сведения и соответствие конкретных репозиториев необходимо перепроверить по актуальным исходникам; сборка не выполнялась.

Кандидаты на проверку: Original FM-1 (FM), Felucca (многодвижковый синтезатор), Clipper (23 движка), SLOOP (грувбокс), Optimist (модульная платформа), Scintilla (по мотивам Elka Synthex), FM-1 SID (SID), AEther (спектральный синтез). Совместимость не подтверждена.

Предложенная ранее последовательность сборки (проверить наличие скрипта и инструкции перед запуском):

```bash
brew install cmake ninja
git clone --recurse-submodules https://github.com/joakimeriksson/fm1-emu.git
cd fm1-emu
tools/build_plugin.sh
```

Также может понадобиться Rust. Предполагались выходные файлы `FM-1.component`, `FM-1.vst3`, `FM-1.clap` в соответствующих каталогах `~/Library/Audio/Plug-Ins/`. В Logic искать среди AU Instruments после успешной валидации; точное имя производителя проверить.

### Нативный перенос DSP

Извлечь звуковые движки Felucca или других открытых прошивок и обернуть в JUCE либо другой совместимый слой. Это потенциально снижает нагрузку, позволяет реализовать полифонию, автоматизацию, собственный GUI и мобильные сборки. Необходимо проверить лицензию каждого компонента (ранее для Felucca упоминалась MIT, но это не подтверждено аудитом).

Предварительная оценка сложности из обсуждения, не результаты тестов:

| Задача | Сложность / 10 | Ориентир |
|---|---:|---|
| Установка готового AU Apple Silicon | 1 | 5–15 минут |
| Сборка из исходников | 2 | 15–60 минут |
| Изменение GUI | 4 | 1–3 дня |
| Intel Mac | 4 | 1–3 дня |
| High Sierra | 7 | 3–14 дней |
| Нативный перенос DSP | 6 | 1–4 недели |
| Собственный эмулятор | 10 | Несколько месяцев |

## 3. Каталог исходников

Все ссылки ниже были предложены в беседе. Это кандидаты, а не проверенный список совместимых или юридически разрешённых для интеграции компонентов. Сложность условная.

### Синтезаторы и DSP

| Проект | Назначение | Сложность |
|---|---|---|
| [DaisySP](https://github.com/daisyaudio/DaisySP) | Осцилляторы, фильтры, FM, ударные, физическое моделирование, granular, looper | Низкая |
| [Soundpipe](https://github.com/PaulBatchelor/Soundpipe) | C DSP, FM, granular, PADsynth, физическое моделирование | Низкая |
| [Felucca](https://github.com/hugelton/Felucca) | Многодвижковый FM-1 | Средняя |
| [Mutable Instruments Eurorack](https://github.com/pichenettes/eurorack) | Plaits, Braids, Rings, Clouds, Elements и др. | Средняя |
| [Dexed](https://github.com/asb2m10/dexed) | DX7 FM | Средняя |
| [MicroDexed](https://github.com/probonopd/MicroDexed) | Компактный DX7 | Средняя |
| [Surge XT](https://github.com/surge-synthesizer/surge) | Гибридный синтезатор | Высокая |
| [Odin 2](https://github.com/TheWaveWarden/odin2) | Модульный полифонический синтезатор | Высокая |
| [Helm](https://github.com/mtytel/helm) | Субтрактивный синтез | Средняя |
| [ZynAddSubFX](https://github.com/zynaddsubfx/zynaddsubfx) | Аддитивный, субтрактивный, PADsynth | Высокая |
| [DISTRHO-Ports / TAL NoiseMaker](https://github.com/DISTRHO/DISTRHO-Ports) | Виртуальный аналоговый синтез | Средняя |
| [synthv1](https://github.com/rncbc/synthv1) | Субтрактивный | Средняя |
| [padthv1](https://github.com/rncbc/padthv1) | PADsynth | Средняя |

Mutable Instruments: Plaits — многодвижковый синтез; Braids — цифровой синтез; Rings и Elements — физическое моделирование; Clouds — granular; Warps — модуляция и вокодер; Ripples — фильтр (наличие переносимого цифрового DSP требует отдельной проверки, это аналоговый модуль); Tides — модуляция.

### Семплеры

| Проект | Назначение | Сложность |
|---|---|---|
| [TinySoundFont](https://github.com/schellingb/TinySoundFont) | Компактный SF2, один заголовочный файл | Очень низкая |
| [FluidSynth](https://github.com/FluidSynth/fluidsynth) | SoundFont | Низкая |
| [sfizz](https://github.com/sfztools/sfizz) | SFZ, мультисемплирование | Средняя |
| [Shortcircuit XT](https://github.com/surge-synthesizer/shortcircuit-xt) | Продвинутый семплер | Высокая |
| [samplv1](https://github.com/rncbc/samplv1) | Полифонический семплер | Средняя |
| [drumkv1](https://github.com/rncbc/drumkv1) | Ударные | Средняя |
| [JUCE](https://github.com/juce-framework/JUCE) | SamplerSound / SamplerVoice | Очень низкая |

Требования к простому семплеру: один WAV с транспонированием по всей клавиатуре; один WAV на октаву; отдельный WAV на каждую ноту. Для GM — TinySoundFont с отдельно лицензированным GM SoundFont. Для сложных мультисемплов — sfizz.

### Грануляторы, луперы, изменение темпа

| Проект | Назначение |
|---|---|
| [Clouds](https://github.com/pichenettes/eurorack/tree/master/clouds) | Гранулярная обработка |
| [Mutable Instruments / Beads](https://github.com/pichenettes) | Гранулярный процессор; доступность исходников не подтверждена |
| [DaisySP](https://github.com/daisyaudio/DaisySP) | Granular Player, Looper |
| [Soundpipe](https://github.com/PaulBatchelor/Soundpipe) | Granular, time stretch |
| [SooperLooper](https://github.com/essej/sooperlooper) | Многодорожечный лупер |
| [SoundTouch](https://codeberg.org/soundtouch/soundtouch) | Time stretch, pitch shift |
| [Signalsmith Stretch](https://github.com/Signalsmith-Audio/signalsmith-stretch) | Изменение темпа и высоты |

### Эффекты

| Проект | Назначение |
|---|---|
| [Airwindows](https://github.com/airwindows/airwindows) | Большая коллекция компактных эффектов |
| [ChowDSP Utils](https://github.com/Chowdhury-DSP/chowdsp_utils) | DSP для JUCE |
| [Dragonfly Reverb](https://github.com/michaelwillis/dragonfly-reverb) | Реверберация |
| [Freeverb3](https://github.com/jiixyj/freeverb3) | Реверберация |
| [Guitarix](https://github.com/brummer10/guitarix) | Гитарные усилители и эффекты |
| [MDA Plugins](https://github.com/hollance/mda-plugins-juce) | Классические лёгкие эффекты и инструменты |
| [FAUST](https://github.com/grame-cncm/faust) | Генерация DSP-кода |

## 4. Архитектура

Один независимый DSP-движок — несколько вариантов сборки. Не использовать AU/VST как обязательный внутренний формат: на мобильных платформах предпочтительны нативные встроенные инструменты. Отделить DSP, MIDI, параметры, пресеты и GUI от форматов плагинов. Предусмотреть sample rate, размер блока, полифонию, сохранение состояния, автоматизацию, отсутствие выделения памяти и блокировок в аудиопотоке.

```text
Crawfish-Instruments/
├── README.md
├── ROADMAP.md
├── CATALOG.md
├── THIRD_PARTY_LICENSES.md
├── CMakeLists.txt
├── engines/
│   ├── analog/
│   ├── fm/
│   ├── wavetable/
│   ├── granular/
│   ├── sampler/
│   ├── soundfont/
│   ├── physical-modeling/
│   └── drums/
├── effects/
│   ├── reverb/
│   ├── delay/
│   ├── modulation/
│   └── dynamics/
├── loopers/
├── third_party/
├── common/
├── gui/
├── presets/
├── wrappers/
│   ├── au/
│   ├── auv3/
│   ├── vst3/
│   ├── clap/
│   ├── standalone/
│   └── crawfish/
├── tests/
└── docs/
```

## 5. Планируемые продукты

| Название (рабочее) | Основа / назначение |
|---|---|
| Crawfish Analog | DaisySP, аналоговый синтез |
| Crawfish FM | Dexed / MicroDexed |
| Crawfish Multi | Felucca / Plaits |
| Crawfish Wave | Wavetable DSP |
| Crawfish Grain | Clouds / Soundpipe |
| Crawfish Sampler | JUCE, WAV |
| Crawfish Multisampler | sfizz, SFZ |
| Crawfish GM | TinySoundFont, SF2 |
| Crawfish Drums | DaisySP, синтез ударных |
| Crawfish Drum Sampler | JUCE |
| Crawfish Strings | Rings, струны |
| Crawfish Physical | Rings / Elements |
| Crawfish Pad | Soundpipe / PADsynth |
| Crawfish Looper | DaisySP |
| Crawfish Retro | SID / PSG |
| Crawfish FM1 | FM-1 Emulator |
| Crawfish FX | Airwindows |

## 6. Целевые платформы

| Платформа | Native | Плагины (цель) | Standalone |
|---|---|---|---|
| macOS Apple Silicon | Да | AU, VST3, CLAP, AUv3 при необходимости | Да |
| macOS Intel | Да | AU, VST3, CLAP | Да |
| macOS High Sierra 10.13 | Да | AU, VST3 | Да |
| Windows | Да | VST3, CLAP | Да |
| Linux | Да | VST3, CLAP, LV2 | Да |
| iOS | Да | AUv3 | Да |
| Android | Да | Встроенные инструменты | Да |

Особое требование: школьные Intel iMac 2017/2018, High Sierra и Logic Pro X 10.4.4/10.4.8. Проверять версии компиляторов, SDK, JUCE, deployment target, зависимости, x86-64 и ARM64. Современные версии библиотек могут не поддерживать старую macOS. Матрица — цели, не подтверждённая совместимость.

## 7. Лицензии и авторство

Предпочтительны MIT, BSD, Apache-2.0. LGPL требует анализа условий связывания и распространения; GPL может потребовать предоставления исходников производного продукта при распространении; AGPL добавляет обязательства для сетевого использования. Проверять конкретную версию и отдельные файлы, включая DSP, GUI, пресеты, ROM и звуковые банки. JUCE также имеет собственные лицензионные условия. Не считать весь репозиторий автоматически MIT по лицензии одного модуля.

Использование открытого DSP не лишает автора прав на самостоятельно созданную DAW, GUI и интеграционный код. Необходимо корректно указывать происхождение сторонних компонентов, сохранять copyright и лицензионные уведомления. Лицензию самого Crawfish-Instruments выбрать после аудита. Не включать чужие прошивки и ROM без проверки прав на распространение.

## 8. Приоритеты и дальнейшие действия

1. Создать расширенный CATALOG.md на 50–100 проектов: URL, версия/commit, лицензия, язык, зависимости, размер, наличие готовых плагинов, отделимость DSP, платформы, сложность, образовательная ценность и приоритет.
2. Исследовать не только плагины, но и прошивки Daisy Seed, Teensy, RP2040, STM32, ESP32, M-VAVE FM-1, Organelle и других музыкальных устройств. Crawfish Studio при этом остаётся DAW для компьютеров и мобильных устройств, а не MCU.
3. Первые кандидаты: DaisySP, TinySoundFont, JUCE Sampler, Mutable Instruments, Airwindows. Проверить разрешительность лицензий и зависимости до включения.
4. Создать минимальный общий интерфейс DSP и один тестовый инструмент (например WAV-семплер), проверить MIDI, аудио, полифонию, параметры и сохранение состояния.
5. Собрать тестовый AU на Apple Silicon, затем x86-64 с целевой High Sierra и проверить в Logic 10.4.4. Отдельно исследовать готовый FM-1 Emulator.
6. Проверить нативное подключение в Crawfish DAW, затем Windows, Linux, Android, iOS и дополнительные форматы плагинов.
7. Создать единый GUI, ориентированный на простоту и образовательный процесс, документацию и тесты.

## 9. Статус и ограничения

- Репозиторий создан; в рамках беседы исходники не добавлялись.
- Все перечисленные ссылки сохранены из обсуждения, но доступность, актуальные лицензии и содержание сторонних репозиториев не перепроверялись.
- Сборки AU/VST, эмулятора FM-1 и мобильных версий не выполнялись.
- Оценки сложности, имена продуктов и структура являются предложениями, а не утверждёнными решениями.
- Не отмечать этапы завершёнными до реальной проверки. Перед интеграцией изучить текущую архитектуру Crawfish-DAW и согласовать общий интерфейс.
