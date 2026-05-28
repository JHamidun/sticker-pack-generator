# sticker-pack-generator

End-to-end pipeline для создания Telegram-стикерпаков. От идеи персонажа до залитых
75 стикеров — статичных и анимированных с прозрачным фоном.

Battle-tested на паках [@promptegg](https://t.me/addstickers/promptegg) (статичный, 75 webp)
и [@promptegga](https://t.me/addstickers/promptegga) (анимированный, 75 VP9-alpha webm).

## Что внутри

```
sticker-pack-generator/
├── SKILL.md                       # Claude Code skill entry point
├── README.md                      # этот файл
├── .env.example                   # копируй в .env
├── LICENSE                        # MIT
├── references/
│   ├── static-character-design.md # как держать 75 эмоций консистентными
│   ├── sample-mascot-prompt.txt   # шаблон промпта для мастера
│   ├── sample-emotions.json       # пример списка эмоций
│   ├── sample-mapping.json        # пример emoji→name маппинга
│   ├── telegram-stickers-spec.md  # формат, лимиты, подводные камни
│   ├── vp9-alpha-encoder-setup.md # сборка Google webm-tools в WSL
│   ├── sam2-rembg-pipeline.md     # маски для анимации
│   ├── telegram-bot-flows.md      # Telethon → @Stickers
│   └── troubleshooting.md         # реальные провалы и фиксы
└── scripts/
    ├── _config.py                 # env-loader
    ├── _telethon_base.py          # общие хелперы
    ├── cuda_init.py               # CUDA DLL bootstrap (import first)
    │   --- STATIC ---
    ├── gen_mascot_reference.py    # один мастер-кадр через gpt-image
    ├── gen_emotion.py             # одна эмоция через edits API
    ├── batch_gen_emotions.py      # JSON-список → батч
    ├── tight_crop_alpha.py        # rembg + bbox crop → 512px webp
    ├── upload_static_pack.py      # /newpack → /addsticker × N → /publish
    │   --- ANIMATED ---
    ├── process_one.py             # 1 MP4 → 1 VP9-alpha webm
    ├── batch_process.py           # папка MP4 → папка webm
    │   --- TELEGRAM ---
    ├── create_pack.py             # /newvideopack
    ├── add_to_pack.py             # /addsticker missing
    ├── replace_in_pack.py         # /replacesticker by emoji
    ├── clean_pack.py              # /delsticker extras/duplicates
    └── check_pack.py              # dump pack state
```

## Quick start

```bash
git clone https://github.com/JHamidun/sticker-pack-generator.git
cd sticker-pack-generator
cp .env.example .env
# fill in TELEGRAM_API_ID, TELEGRAM_API_HASH, OPENAI_API_KEY

python -m pip install telethon rembg[gpu] onnxruntime-gpu pillow opencv-python
python -m pip install nvidia-cublas-cu12 nvidia-cudnn-cu12 nvidia-cuda-runtime-cu12
# Optional for animated phase:
python -m pip install sam2 torch
```

### Phase A — Создать статичный пак (~1ч на 75 стикеров)

1. Опиши персонажа в `mascot-prompt.txt` (см. `references/sample-mascot-prompt.txt`).
2. Сгенерируй мастер-кадр:
   ```bash
   python scripts/gen_mascot_reference.py \
       --prompt-file mascot-prompt.txt \
       --out mascot/master.png
   ```
3. Составь список эмоций в `emotions.json` (см. `references/sample-emotions.json`).
4. Запиши инвариант в `constraints.txt` (см. блок `ABSOLUTE CONSTRAINTS` в шаблоне).
5. Сгенерируй 75 эмоций:
   ```bash
   python scripts/batch_gen_emotions.py \
       --master mascot/master.png \
       --emotions emotions.json \
       --constraints constraints.txt \
       --out-dir emotions/
   ```
6. Cut фон + crop:
   ```bash
   python scripts/tight_crop_alpha.py \
       --in-dir emotions/ --out-dir final/
   ```
7. Залей в Telegram (нужен `mapping.json` с `[{"name":..., "emoji":...}]`):
   ```bash
   python scripts/upload_static_pack.py \
       --short mypack --title "My Pack" \
       --media-dir final/ --mapping mapping.json
   ```

### Phase B — Анимация (~1ч на 75 стикеров на RTX 4090)

Требования: WSL с собранным Google `webm-tools/alpha_encoder` (см.
`references/vp9-alpha-encoder-setup.md`), SAM2 checkpoint, NVIDIA GPU.

1. Сгенерируй MP4-анимации (любым AI-генератором — Veo, Sora, Kling и т.п.).
2. Прогони через SAM2 pipeline:
   ```bash
   python scripts/batch_process.py \
       --mp4-dir mp4s/ --out-dir webms/
   ```
3. Залей или замени в существующем паке:
   ```bash
   python scripts/replace_in_pack.py \
       --short mypack --webm-dir webms/ --mapping mapping.json
   ```

## Главное

1. **VP9 alpha не работает через ffmpeg.** Только Google `alpha_encoder` правильно
   муксит альфу через BlockAdditional. Linux-only — гоняй через WSL.
2. **Белый персонаж на белом фоне ломает rembg и SAM2 поодиночке.** Решение:
   rembg-маска на кадре 0 как seed для SAM2 propagate.
3. **Отлетающий реквизит требует per-frame chromakey** поверх SAM2-маски.
4. **75 эмоций одного персонажа = master + edits API + invariant constraints.**
   Иначе характер уплывает каждые 5 генераций.
5. **256KB лимит** на видео-стикер — патч `alpha_encoder.cc` на CBR 50kbps.
6. **FloodWait после ~37 быстрых replace** — встрой retry с паузой.

## Зачем

После создания пака `promptegg` я сохранил пайплайн как Claude Code skill +
выложил отдельным репо. Чтобы в следующий раз — одна команда вместо ночи
дебага. Может пригодиться тебе тоже.

Pacis [промптегг](https://t.me/addstickers/promptegg) (static) и
[промптегга](https://t.me/addstickers/promptegga) (animated) — оба про
ИИшницу-Сократа, фирменного маскота моего канала
[@jemal_hamidun](https://t.me/jemal_hamidun) "Готовим ИИшницу".

## License

MIT.
