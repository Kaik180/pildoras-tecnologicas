# 🔀 OmniRoute: un solo endpoint, muchos tiers gratuitos de IA

> **Píldora tecnológica · 2º DAM · Proyecto Intermodular 2026/2027**
> ⏱️ 5 minutos · 💻 Demo en terminal · 🧩 3 mini-bloques: OmniRoute → Rust → truco extra

## ⏱️ Guion de la charla

| Min | Bloque | Qué hago |
|-----|--------|----------|
| 0:00 | Gancho | "¿Cuántos tokens os quedáis sin usar cada mes?" |
| 0:20 | 1. ¿Qué es? | Explicar OmniRoute |
| 1:10 | 2. ¿Para qué sirve? | Casos de uso |
| 2:00 | 3. ¿Cómo se utiliza? | **Demo en vivo** (terminal + `curl`) |
| 3:40 | 🦀 Noticia: migraciones a Rust | Copilot y Bun |
| 4:30 | 💡 Truco extra | Tests como "oráculo" para portar código |
| 5:00 | Fin | Cortar |

---

## 1. ¿Qué es? 🤔

- **OmniRoute** es un **gateway de IA** gratuito y open source (licencia MIT).
- Expone **un único endpoint compatible con la API de OpenAI**: `http://localhost:20128/v1`.
- Detrás conecta **cientos de proveedores** de LLM (el proyecto habla de ~394).
- Tú **añades tus propias credenciales** (API keys / cuentas) de varios proveedores con *tier* gratuito.
- Cuando un proveedor agota su cuota o falla, **salta automáticamente al siguiente** (*fallback*).

```text
Tu IDE / CLI / script
        │   (una sola URL + una sola key)
        ▼
 ┌───────────────┐
 │   OmniRoute   │  ← estrategias de enrutado, fallback, caché, compresión
 └──┬────┬────┬──┘
    ▼    ▼    ▼
 Groq  Mistral  Gemini  ...  (tus credenciales de cada tier gratuito)
```

> ⚠️ **Aclaración:** OmniRoute **no regala tokens**. Suma las cuotas gratuitas de los proveedores a los que **tú** te registras.

---

## 2. ¿Para qué sirve? 🎯

- 🧱 **Apilar cuotas gratuitas**: varias cuentas/proveedores = más tokens al mes que con uno solo. El proyecto estima ~1.600 millones de tokens/mes sumando todos los tiers gratuitos (es una estimación suya, **no una garantía**).
- 🔁 **Resiliencia**: si Groq se queda sin cuota, la petición sigue por otro proveedor sin cambiar tu código.
- 🔌 **Una sola configuración** para herramientas como Claude Code, Codex, Cursor o Cline.
- 🧪 **Prototipar y estudiar gratis**: ideal para proyectos de clase (como este intermodular).
- 📊 **Observabilidad**: dashboard con uso y cuota restante; cada respuesta incluye la cabecera `X-OmniRoute-Decision` (qué proveedor la atendió).

### ⚠️ Cuidado
- Cada proveedor tiene **sus propios términos y límites**: léelos antes de conectar una cuenta.
- Algunos están marcados `tos: avoid` y se excluyen del modo `auto` por defecto.
- **Nunca subas tus API keys a GitHub** (usa `.env` + `.gitignore`).

---

## 3. ¿Cómo se utiliza? 🛠️

### Paso 1 · Instalar y arrancar

```bash
npm install -g omniroute
omniroute
```

- Dashboard: <http://localhost:20128>
- API: <http://localhost:20128/v1>

### Paso 2 · Conectar proveedores

1. Abre el dashboard → **Providers**.
2. Elige un proveedor con tier gratuito y pega **tu** API key.
3. Repite con 2-3 proveedores más.
4. Copia tu clave de OmniRoute en **Dashboard → Endpoints**.

### Paso 3 · Comprobar que funciona

```bash
curl http://localhost:20128/v1/models \
  -H "Authorization: Bearer TU_CLAVE_OMNIROUTE"
```

### Paso 4 · Hacer una petición (modelo `auto` = que decida el router)

```bash
curl http://localhost:20128/v1/chat/completions \
  -H "Authorization: Bearer TU_CLAVE_OMNIROUTE" \
  -H "Content-Type: application/json" \
  -d '{"model":"auto","messages":[{"role":"user","content":"Hola, ¿qué eres?"}]}'
```

### Paso 5 · Usarlo desde código (Python, con el SDK de OpenAI)

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:20128/v1",   # ← lo único que cambia
    api_key="TU_CLAVE_OMNIROUTE",
)

resp = client.chat.completions.create(
    model="auto",
    messages=[{"role": "user", "content": "Explícame git revert en 2 líneas"}],
)
print(resp.choices[0].message.content)
```

> 💡 Cualquier librería que acepte `base_url` compatible con OpenAI funciona igual.

---

## 🦀 Noticia: las migraciones a Rust

Varias herramientas conocidas han pasado a **Rust** en 2026, **usando IA para portar el código**:

| Proyecto | Cambio | Dato clave (según la fuente) |
|----------|--------|------------------------------|
| **GitHub Copilot (runtime)** | TypeScript/Node.js → Rust | +800.000 líneas de Rust, ~14,5 semanas, 128 PRs. Arranque de ~5,25 s a ~292 ms |
| **Bun** | Zig → Rust | Port "mecánico", ~99,8 % de los tests previos pasando en Linux x64 (estado a mediados de 2026) |
| **Codex CLI** | TypeScript → Rust | Binario nativo, sin depender de Node.js (2025) |

### ¿Por qué Rust?
- ⚡ Menos tiempo de arranque y menos memoria.
- 📦 Un binario nativo, sin runtime (Node.js) que instalar.
- 🛡️ Seguridad de memoria sin *garbage collector*.

### Pero ojo ⚖️
- Prisma hizo el camino **inverso**: dejó su motor en Rust y volvió a TypeScript (curva de aprendizaje, despliegue más complejo).
- Rust **no siempre compensa**: depende del problema y del equipo.
- Parte de las cifras vienen de **blogs secundarios**: contrasta con la fuente oficial.

---

## 💡 Truco extra: el *test suite* como oráculo

Lo más interesante de estos portes **no es Rust, es el método**:

1. Tienes un programa con **buenos tests**.
2. Pides a un agente de IA que lo **reescriba en otro lenguaje**.
3. Los **mismos tests** dicen si el resultado se comporta igual.
4. Migras **por partes** (componente a componente), no de golpe.

```text
Tests existentes  →  la "especificación" que no miente
IA escribe código →  los tests lo aprueban o lo rechazan
```

**Conclusión:** sin tests, no hay migración segura. Con tests, la IA se vuelve una herramienta muy potente.

🔗 **Y aquí conecta con OmniRoute:** el port de Copilot reportó costes de cientos de miles de dólares en tokens (≈120 k$ según The Register). Para **proyectos de clase**, apilar tiers gratuitos con OmniRoute es una forma de experimentar sin gastar.

---

## 📌 Cheat sheet (resumen)

```bash
npm install -g omniroute          # instalar
omniroute                         # arrancar (puerto 20128)
# Dashboard → Providers → añadir tus API keys gratuitas
# Dashboard → Endpoints → copiar tu clave
curl localhost:20128/v1/models -H "Authorization: Bearer CLAVE"
# En tu código: base_url="http://localhost:20128/v1", model="auto"
```

## 📚 Fuentes

- [OmniRoute (repositorio, README)](https://github.com/cheaper-inference/OmniRoute)
- [GitHub Blog: Migrating the GitHub Copilot runtime to Rust, using Copilot](https://github.blog/ai-and-ml/migrating-the-github-copilot-runtime-to-rust-using-copilot/)
- [Bun: Bun in Rust](https://bun.com/blog/bun-in-rust)
- [InfoQ: Bun AI rewrite Zig → Rust](https://www.infoq.com/news/2026/09/bun-ai-rewrite-zig-rust-4-months/)
- [InfoQ: Codex CLI native Rust rewrite](https://www.infoq.com/news/2025/06/codex-cli-rust-native-rewrite)
- [The Register: Copilot runtime port to Rust](https://theregister.com/devops/2026/09/18/microsoft-agentically-ports-copilot-runtime-to-rust-for-120k/5297549)
- [JetBrains: Rewriting in Rust](https://blog.jetbrains.com/rust/2026/08/10/rewriting-in-rust/)
