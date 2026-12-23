---
base_model: Qwen/Qwen3-0.6B
library_name: peft
pipeline_tag: text-generation
license: apache-2.0
tags:
- lora
- support
- sft
---

# Qwen3-0.6B · LoRA para soporte

## Modelo

Adaptador LoRA de [Qwen/Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B) para clasificar incidencias de soporte y generar una respuesta breve en JSON con categoría, prioridad y respuesta.

Para utilizarlo, carga el modelo base con Transformers y aplica el adaptador mediante PEFT. Las evaluaciones se realizaron con `enable_thinking=False`.

## Datos

Se utilizaron incidencias ficticias de soporte en español, separadas en 240 ejemplos de entrenamiento, 30 de validación y 30 de test. Los cuatro ejemplos del prompt few-shot proceden del conjunto de entrenamiento. El test se reservó para la comparación final.

## Configuración

- Método: LoRA con TRL y PEFT.
- Épocas: 2.
- Rango: 8; alpha: 16; dropout: 0,05.
- Tasa de aprendizaje: 0,0002; optimizador: AdamW.
- Batch: 2; acumulación de gradientes: 4.
- Longitud máxima configurada: 768 tokens; semilla: 42.
- Dispositivo: MPS en macOS. El entrenamiento duró aproximadamente 11 minutos y 28 segundos.

## Resultados

Comparación sobre los mismos 30 casos de test. Los porcentajes se calculan sobre todos los casos, sin reparar las respuestas.

| Métrica | Base | Few-shot | LoRA |
|---|---:|---:|---:|
| JSON válido | 100 % | 100 % | 100 % |
| Esquema válido | 96,67 % | 90 % | 100 % |
| Categoría correcta | 46,67 % | 50 % | 86,67 % |
| Prioridad correcta | 23,33 % | 63,33 % | 96,67 % |
| Ambas correctas | 10 % | 33,33 % | 86,67 % |

LoRA acertó categoría y prioridad simultáneamente en 26 de 30 casos, frente a 10 de 30 con few-shot y 3 de 30 con el modelo base.

## Licencia

El modelo base se distribuye bajo [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0). Esta ficha identifica el adaptador bajo la misma licencia. Los datos sintéticos del curso se distribuyen bajo MIT según el repositorio de la práctica.

## Limitaciones

La evaluación utiliza una muestra pequeña de incidencias sintéticas. Los resultados describen esta tarea y estos datos; conviene evaluar con casos reales representativos antes de utilizar el adaptador en producción. La utilidad del texto de respuesta requiere revisión adicional.
