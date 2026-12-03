# OmniRoute: un solo endpoint, muchos tiers gratuitos de IA

Píldora tecnológica · 2º DAM · Proyecto Intermodular 2026/2027

## 1. ¿Qué es?

- **OmniRoute** es un gateway de IA gratuito y open source (licencia MIT).
- Ofrece **un único endpoint compatible con la API de OpenAI**: `http://localhost:20128/v1`.
- Detrás conecta cientos de proveedores de LLM.
- Tú añades **tus propias credenciales** de varios proveedores con tier gratuito.
- Si un proveedor agota su cuota o falla, salta automáticamente al siguiente (*fallback*).

```text
Tu IDE / CLI / script
        |   (una URL + una clave)
        v
   OmniRoute
    |     |     |
  Groq  Mistral  Gemini ...   (tus credenciales gratuitas)
```

Nota: OmniRoute **no regala tokens**. Suma las cuotas gratuitas de los proveedores a los que te registras tú.

## 2. ¿Para qué sirve?

- Sumar cuotas gratuitas de varios proveedores y tener más tokens al mes (el proyecto estima ~1.600 millones, sin garantía).
- Seguir funcionando cuando un proveedor se queda sin cuota, sin cambiar el código.
- Configurar una sola vez herramientas como Claude Code, Codex, Cursor o Cline.
- Prototipar y estudiar sin gastar dinero.

Cuidado:

- Cada proveedor tiene sus propios términos y límites: léelos antes de conectar una cuenta.
- Nunca subas tus API keys a GitHub (usa `.env` y `.gitignore`).

## 3. ¿Cómo se utiliza?

**Instalar y arrancar**

```bash
npm install -g omniroute
omniroute
```

Dashboard en `http://localhost:20128`.

**Conectar proveedores**

1. Dashboard, apartado **Providers**.
2. Añade tu API key de 2 o 3 proveedores con tier gratuito.
3. Copia tu clave de OmniRoute en **Endpoints**.

**Probar con curl** (`auto` deja que el router elija el modelo)

```bash
curl http://localhost:20128/v1/chat/completions \
  -H "Authorization: Bearer TU_CLAVE_OMNIROUTE" \
  -H "Content-Type: application/json" \
  -d '{"model":"auto","messages":[{"role":"user","content":"Hola"}]}'
```

**Usar desde Python** (solo cambia `base_url`)

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:20128/v1",
    api_key="TU_CLAVE_OMNIROUTE",
)

resp = client.chat.completions.create(
    model="auto",
    messages=[{"role": "user", "content": "Explícame git revert en 2 líneas"}],
)
print(resp.choices[0].message.content)
```

## Noticia: migraciones a Rust

En 2026 varias herramientas conocidas han pasado a Rust usando IA para portar el código.

| Proyecto | Cambio | Dato (según la fuente) |
|----------|--------|------------------------|
| GitHub Copilot (runtime) | TypeScript a Rust | +800.000 líneas, ~14,5 semanas, arranque de ~5,25 s a ~292 ms |
| Bun | Zig a Rust | ~99,8 % de los tests previos pasan (Linux x64, mediados de 2026) |
| Codex CLI | TypeScript a Rust | Binario nativo sin Node.js (2025) |

Por qué Rust: menos tiempo de arranque, menos memoria y un binario nativo sin runtime.

Pero no siempre compensa: Prisma hizo el camino inverso y volvió de Rust a TypeScript.

## Truco extra: los tests como oráculo

Lo interesante de estos portes es el método, no Rust:

1. Partes de un programa con buenos tests.
2. Un agente de IA lo reescribe en otro lenguaje.
3. Los mismos tests dicen si se comporta igual.
4. Se migra por partes, no de golpe.

Sin tests no hay migración segura. Y el port de Copilot costó cientos de miles de dólares en tokens (~120 k$ según The Register): para proyectos de clase, OmniRoute permite experimentar gratis.

## Cheat sheet

```bash
npm install -g omniroute
omniroute
# Dashboard: Providers (tus keys) y Endpoints (tu clave)
curl localhost:20128/v1/models -H "Authorization: Bearer CLAVE"
# En código: base_url="http://localhost:20128/v1", model="auto"
```

## Fuentes

- [OmniRoute (repositorio)](https://github.com/cheaper-inference/OmniRoute)
- [GitHub Blog: Copilot runtime a Rust](https://github.blog/ai-and-ml/migrating-the-github-copilot-runtime-to-rust-using-copilot/)
- [Bun in Rust](https://bun.com/blog/bun-in-rust)
- [InfoQ: Bun, Zig a Rust](https://www.infoq.com/news/2026/09/bun-ai-rewrite-zig-rust-4-months/)
- [InfoQ: Codex CLI en Rust](https://www.infoq.com/news/2025/06/codex-cli-rust-native-rewrite)
- [The Register: Copilot runtime a Rust](https://theregister.com/devops/2026/09/18/microsoft-agentically-ports-copilot-runtime-to-rust-for-120k/5297549)
