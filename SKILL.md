---
name: sticker-pack-generator
description: Создание Telegram-стикерпаков end-to-end — от персонажа через gpt-image-2 до анимированных VP9-alpha webm. Покрывает обе фазы. Используй когда просят "сделай стикерпак", "придумай маскота для канала", "75 эмоций персонажа", "анимированный стикер с альфой", "пак из mp4", "залей в Telegram", "transparent webm", "VP9 alpha". Решает «белый персонаж на белом фоне» через rembg seed + SAM2 propagate, держит 75 эмоций консистентными через master+edits API, ловит отлетающий реквизит через per-frame chromakey.
---

# Sticker Pack Generator

> End-to-end пайплайн от идеи до залитого пака. Покрывает две фазы:
> **Phase A — статичный** (создание персонажа + 75 эмоций через gpt-image-2)
> **Phase B — анимация** (MP4 → VP9 alpha webm с прозрачным фоном).
>
> Battle-tested на 75-стикерных паках @promptegg (статичный) и @promptegga (анимированный).
>
> GitHub: https://github.com/JHamidun/sticker-pack-generator

## Когда использовать

- «Сделай маскота для канала и пак из 75 эмоций»
- «Хочу анимированный стикерпак с прозрачным фоном»
- «Залей готовые webm в Telegram-пак с правильным маппингом эмодзи»
- «У персонажа пропадает рука / реквизит / тело на анимации»
- «Замени стикер в существующем паке»

## Phase A — Создание персонажа (gpt-image-2)

### Проблема консистентности

OpenAI gpt-image-2 делает отличные one-offs, но если попросить 75 эмоций «того
же персонажа» — каждая уезжает: глаза смещаются, аксессуары пропадают, стиль
плывёт между cartoon/3D/anime, появляются третьи руки. Для стикерпака нужно
чтобы это были 75 поз ОДНОГО персонажа, не 75 похожих.

### Решение

```
1. Master reference (один кадр в нейтральной позе со ВСЕМИ деталями)
   → images/generations endpoint, 1024×1024, high quality
2. Для каждой эмоции — images/edits с master.png как ref
   prompt = "Variation of SAME character... CHANGE FOR THIS EMOTION: <...>
            ABSOLUTE CONSTRAINTS — preserve: <invariant block>"
3. rembg + tight crop → 512px webp с прозрачным фоном
4. /newpack → /addsticker × N → /publish
```

### Скрипты

```bash
# Master reference
python scripts/gen_mascot_reference.py \
    --prompt-file mascot-prompt.txt --out mascot/master.png

# Batch 75 эмоций
python scripts/batch_gen_emotions.py \
    --master mascot/master.png \
    --emotions emotions.json \
    --constraints constraints.txt \
    --out-dir emotions/

# rembg cut + tight crop → webp 512px
python scripts/tight_crop_alpha.py --in-dir emotions/ --out-dir final/

# Upload в новый пак
python scripts/upload_static_pack.py \
    --short mypack --title "My Pack" \
    --media-dir final/ --mapping mapping.json
```

См. [`references/static-character-design.md`](references/static-character-design.md)
для детального обсуждения консистентности, шаблон промпта в
[`references/sample-mascot-prompt.txt`](references/sample-mascot-prompt.txt).

## Phase B — Анимация (SAM2 + VP9 alpha)

### Главные находки (read first, save hours)

1. **VP9 alpha = Google `webm-tools/alpha_encoder`, не ffmpeg**. Все ffmpeg/libvpx
   сборки молча роняют альфу в yuv420p. Используй Google'овский `alpha_encoder`
   (BlockAdditional muxing). Linux-only — гоняй через WSL.

2. **Белый персонаж на белом фоне ломает rembg и SAM2 поодиночке**. rembg теряет
   белое тело на motion-blur кадрах. SAM2 с одним кликом тоже теряет — нет
   градиента у белого тела. **Решение: rembg на кадре 0 → seed-маска → SAM2
   propagate через 90 кадров через temporal memory**.

3. **Реквизит отлетает = добавь per-frame chromakey**. Если в анимации мик
   отделяется от руки, SAM2 теряет мелкий улетающий объект. Фикс: для каждого
   кадра `final_alpha = SAM2_mask ∪ chromakey(rgb)`.

4. **Размер ≤256KB обязателен**. Патч `alpha_encoder.cc` с `--end-usage=cbr
   --target-bitrate=50`. Battle-tested target: ~70-90KB.

5. **Emoji VS16 normalization**. `norm = lambda e: e.replace('️', '')` перед
   сравнением.

6. **@Stickers FloodWaitError** после ~37 быстрых replace. Retry с
   `await asyncio.sleep(fw.seconds + 5)`.

### Pipeline

```
mp4 → ffmpeg (crop+scale+fps) → JPEG seq
   ↓
rembg(frame 0) ∪ chromakey(frame 0) → seed mask
   ↓
SAM2.add_new_mask(seed) → propagate_in_video → masks_by_frame
   ↓
for each frame i:
  alpha_i = SAM2[i] ∪ chromakey(rgb[i])   ← fixes flying props
  morph close + threshold(<60→0, >180→255) ← kills trails
   ↓
RGBA PNG → raw yuva420p → WSL alpha_encoder → 512×512 webm
   ↓
Telethon → @Stickers /replacesticker
```

### Скрипты

```bash
# 1 MP4 → 1 webm
python scripts/process_one.py --mp4 input.mp4 --out output.webm

# Батч
python scripts/batch_process.py --mp4-dir mp4s/ --out-dir webms/

# Replace в существующем паке
python scripts/replace_in_pack.py \
    --short mypack --webm-dir webms/ --mapping mapping.json
```

См. [`references/sam2-rembg-pipeline.md`](references/sam2-rembg-pipeline.md),
[`references/vp9-alpha-encoder-setup.md`](references/vp9-alpha-encoder-setup.md).

## Telegram-операции

Скрипты для @Stickers (Telethon):

| Скрипт | Действие |
|--------|---------|
| `create_pack.py` | `/newvideopack` — новый анимированный пак |
| `upload_static_pack.py` | `/newpack` — новый статичный пак |
| `add_to_pack.py` | `/addsticker` — добавить недостающие в существующий |
| `replace_in_pack.py` | `/replacesticker` — заменить контент сохранив эмодзи |
| `clean_pack.py` | `/delsticker` — удалить лишние/дубликаты |
| `check_pack.py` | прочитать текущее состояние |

Все скрипты:
- Маппят стикеры по эмодзи (с VS16-нормализацией), не по позиции
- Resumable через progress-файл
- Ловят `FloodWaitError` и ретраят
- Используют общий `_telethon_base.py`

См. [`references/telegram-bot-flows.md`](references/telegram-bot-flows.md).

## Конфигурация

`.env` файл (см. `.env.example`):
- `TELEGRAM_API_ID`, `TELEGRAM_API_HASH` — https://my.telegram.org
- `OPENAI_API_KEY` — для Phase A
- `SAM2_CHECKPOINT`, `SAM2_CONFIG` — для Phase B
- `WSL_DISTRO`, `ALPHA_ENCODER_PATH` — для Phase B

## Что НЕ работает

- ❌ ffmpeg alpha (`-pix_fmt yuva420p ... .webm`) — silent yuv420p
- ❌ rembg per-frame на белом-на-белом — мерцание + дыры
- ❌ SAM2 single click на белом теле — захватит только цветные детали
- ❌ chromakey threshold 235 — белые halo вокруг персонажа (используй 215)
- ❌ Mapping по позиции в паке — Telegram сортирует по дате аплоада, маппить только по эмодзи
- ❌ Параллельные Telethon-процессы на одной .session — SQLite lock
- ❌ `pipe | tail` на длинном процессе — может убить из-за SIGPIPE буфера

## Зависимости

```bash
pip install telethon rembg[gpu] onnxruntime-gpu pillow opencv-python requests
pip install nvidia-cublas-cu12 nvidia-cudnn-cu12 nvidia-cuda-runtime-cu12
# для анимации:
pip install sam2 torch
```

CUDA DLL bootstrap (`cuda_init.py`) обязателен ДО импорта sam2/rembg/torch.

## Структура

```
sticker-pack-generator/
├── SKILL.md, README.md, LICENSE, .env.example, .gitignore
├── references/
│   ├── static-character-design.md   ← новое в Phase A
│   ├── sample-mascot-prompt.txt     ← новое
│   ├── sample-emotions.json         ← новое
│   ├── sample-mapping.json
│   ├── telegram-stickers-spec.md
│   ├── vp9-alpha-encoder-setup.md
│   ├── sam2-rembg-pipeline.md
│   ├── telegram-bot-flows.md
│   └── troubleshooting.md
└── scripts/
    ├── _config.py, _telethon_base.py, cuda_init.py
    │   --- STATIC ---
    ├── gen_mascot_reference.py
    ├── gen_emotion.py
    ├── batch_gen_emotions.py
    ├── tight_crop_alpha.py
    ├── upload_static_pack.py
    │   --- ANIMATED ---
    ├── process_one.py
    ├── batch_process.py
    │   --- TELEGRAM ---
    ├── create_pack.py
    ├── add_to_pack.py
    ├── replace_in_pack.py
    ├── clean_pack.py
    └── check_pack.py
```
