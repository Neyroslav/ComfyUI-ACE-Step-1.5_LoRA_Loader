# ACE-Step 1.5 LoRA Loader

Нода ComfyUI для применения **LoRA к ACE Step 1.5** (только к `diffusion_model.decoder`).

---

## Где должны лежать LoRA

ComfyUI/models/loras/Ace-Step-1.5/<LORA_NAME>/
adapter_config.json
adapter_model.safetensors


---

## Входы

- **ace_model** - модель ACE Step 1.5  
- **lora_name** - папка LoRA  
- **strength** - сила эффекта  
- **mode**
  - `auto_clean` - применить LoRA (с очисткой старой)
  - `disable` - убрать LoRA  
- **debug** - лог в консоль  

---

## Что делает

Загружает LoRA и добавляет её к Linear-слоям декодера.  
Старая LoRA всегда удаляется перед новой - эффект не накапливается.

---

## Выход

Модель с применённой LoRA