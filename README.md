# Verde — Golf Scorecard & Handicap Tracker ⛳

Aplicación web para golfistas amateur que permite registrar rondas de golf, calcular automáticamente el Handicap Index bajo el sistema WHS (World Handicap System) y comparar tu desempeño con amigos.

**URL desplegada:** [verde-golf.vercel.app](https://verde-golf.vercel.app)

---

## Stack tecnológico

| Herramienta | Función | Justificación |
|---|---|---|
| **HTML5 / CSS3 / JavaScript ES6+** | Frontend completo (UI, lógica de negocio, routing SPA) | Se optó por vanilla JS sin frameworks porque la app no requiere virtual DOM ni state management reactivo. Al ser single-file, elimina la necesidad de un build system (bundler, transpiler), lo cual simplifica el deploy. React o Vue agregarían complejidad sin beneficio real para este alcance. |
| **Supabase** | Backend as a Service — Base de datos PostgreSQL, autenticación (Auth), Row Level Security (RLS) | Se eligió sobre Firebase porque Supabase ofrece PostgreSQL completo con JOINs e índices, fundamental para queries relacionales como "traer rondas de mis amigos". Firebase usa NoSQL (Firestore) que dificulta este tipo de consultas. |
| **Vercel** | Hosting y CDN — Deploy automático desde GitHub, HTTPS incluido, dominio .vercel.app | Se eligió por la integración directa con GitHub (deploy automático en cada push) y por las variables de entorno seguras. Netlify es alternativa viable pero Vercel tiene mejor rendimiento en edge functions. |
| **Claude (Anthropic)** | Asistencia de código — Generación, depuración y refactorización | Se usó Claude como copiloto de desarrollo por su ventana de contexto de 200K tokens, ideal para trabajar con un archivo HTML largo donde el contexto completo importa. GitHub Copilot opera a nivel de autocompletado línea a línea, menos útil para features completas. |
| **GitHub** | Control de versiones — Repositorio público con historial de commits iterativos | Versionado del código fuente con commits descriptivos por fase de desarrollo. Branch `main` conectado a Vercel para deploy automático. |
| **Canvas API (nativa del navegador)** | Exportación de tarjeta de jugador a PNG | Se eligió sobre html2canvas por mayor confiabilidad en Safari iOS y por no agregar dependencias externas. |

### Variables de entorno en Vercel

Las credenciales de Supabase se manejan como constantes en el código frontend. Esto es seguro por diseño: la `anon key` de Supabase está diseñada para ser pública, y la seguridad real la proveen las políticas RLS (Row Level Security) que impiden que un usuario acceda a datos de otro. Este patrón está documentado en la [documentación oficial de Supabase](https://supabase.com/docs/guides/auth/row-level-security).

---

## Arquitectura de la aplicación

```
┌─────────────────────────────────────────────────┐
│                   index.html                     │
│  ┌────────────┐ ┌────────────┐ ┌──────────────┐ │
│  │    CSS      │ │   HTML     │ │  JavaScript  │ │
│  │  (tokens,   │ │  (vistas   │ │  (módulos    │ │
│  │  responsive,│ │  SPA con   │ │  separados   │ │
│  │  mobile-    │ │  hash      │ │  por respon- │ │
│  │  first)     │ │  routing)  │ │  sabilidad)  │ │
│  └────────────┘ └────────────┘ └──────┬───────┘ │
└───────────────────────────────────────┼─────────┘
                                        │
              ┌─────────────────────────┼──────────┐
              │        Módulos JS       │          │
              │  ┌─────────┐ ┌─────────┴──────┐   │
              │  │ CONFIG  │ │     AUTH        │   │
              │  │ STATE   │ │  login/register │   │
              │  │ COURSES │ │  sesión/perfil  │   │
              │  └─────────┘ └────────────────┘   │
              │  ┌─────────┐ ┌────────────────┐   │
              │  │  HCP    │ │     DATA        │   │
              │  │ cálculo │ │  CRUD Supabase  │   │
              │  │  WHS    │ │  rondas/amigos  │   │
              │  └─────────┘ └────────────────┘   │
              │  ┌─────────┐ ┌────────────────┐   │
              │  │ ROUTER  │ │      UI         │   │
              │  │  SPA    │ │  renderizado    │   │
              │  │  hash   │ │  de cada vista  │   │
              │  └─────────┘ └────────────────┘   │
              │  ┌─────────────────────────────┐   │
              │  │      EVENT HANDLERS         │   │
              │  │  (event delegation global)  │   │
              │  └─────────────────────────────┘   │
              └────────────────────────────────────┘
                                │
                     ┌──────────▼──────────┐
                     │     Supabase        │
                     │  ┌──────────────┐   │
                     │  │  PostgreSQL  │   │
                     │  │  profiles    │   │
                     │  │  rounds      │   │
                     │  │  holes       │   │
                     │  │  friendships │   │
                     │  └──────────────┘   │
                     │  ┌──────────────┐   │
                     │  │  Auth (JWT)  │   │
                     │  │  RLS         │   │
                     │  └──────────────┘   │
                     └─────────────────────┘
```

### Separación de responsabilidades

El código JavaScript está organizado en **7 módulos** con responsabilidades delimitadas:

- **CONFIG** — Constantes globales (URL Supabase, límites WHS)
- **STATE** — Estado en memoria de la app (usuario, rondas, HCP)
- **COURSES** — Datos de campos de golf (slope, rating, pares)
- **Utils** — Funciones auxiliares reutilizables (toast, formateo, validación)
- **Auth** — Autenticación: login, registro, logout, carga de perfil
- **HCP** — Algoritmo de cálculo de Handicap Index (WHS) y predicción
- **Data** — Operaciones CRUD con Supabase (rondas, hoyos, amigos)
- **Router** — Navegación SPA con hash routing
- **UI** — Renderizado de cada vista (Home, Ronda, Rondas, Leaderboard, Perfil)
- **Event Handlers** — Manejo centralizado de eventos con event delegation

---

## Lógica algorítmica principal

### Cálculo de Handicap Index (WHS)

El algoritmo central de la app implementa la fórmula oficial del World Handicap System:

1. Obtener las últimas 20 rondas del jugador
2. Calcular el diferencial ajustado de cada una: `(113 / slope) × (score - course_rating)`
3. Consultar la tabla WHS para determinar cuántos diferenciales usar según `n` rondas
4. Ordenar diferenciales de menor a mayor y tomar los `k` mejores
5. Calcular el promedio de los `k` mejores y aplicar el ajuste
6. Truncar (no redondear) a 1 decimal
7. Aplicar tope máximo de 54.0

**Complejidad:** O(n log n) por el ordenamiento, pero con n ≤ 20 es efectivamente O(1).

**Casos borde manejados:**
- Menos de 3 rondas → la UI muestra mensaje informativo en vez de un número
- Rondas sin slope/rating → se excluyen del cálculo automáticamente
- HCP resultante > 54.0 → se topa al máximo del sistema

### Predicción de HCP

Se eligió **promedio simple** de los últimos 5 diferenciales en vez de regresión lineal. Con 5 datos de alta varianza (típico en amateur), la tendencia lineal produce proyecciones inestables: 3 rondas malas seguidas proyectarían un HCP absurdamente alto.

---

## Manejo de errores y estados de carga

| Situación | Manejo |
|---|---|
| Fetch a Supabase falla | Try/catch con mensaje descriptivo en español + toast de error |
| Formulario incompleto | Validación antes de enviar: email válido, password ≥ 6 chars, todos los hoyos completos |
| Putts > golpes en un hoyo | Validación lógica: no permite guardar si putts supera golpes |
| INSERT de hoyos falla después de INSERT de ronda | Rollback manual: se elimina la ronda huérfana para mantener consistencia |
| Usuario en Auth sin perfil en BD | Auto-creación de perfil con nombre temporal derivado del email |
| Token JWT expirado mid-session | Supabase maneja refresh automático; si falla, redirige a login |
| Vista sin datos (0 rondas, 0 amigos) | Empty states con icono, mensaje e instrucción clara |

---

## Prompts principales utilizados con Claude

### Prompt 1 — Estructura inicial de la app
> "Necesito crear una app de golf como single-file HTML con Supabase. Tiene que tener auth, registro de rondas con scorecard de 18 hoyos, cálculo de handicap WHS, leaderboard de amigos, y perfil con tarjeta exportable a PNG. El código debe estar organizado en módulos separados por responsabilidad con comentarios explicativos. Mobile-first, responsive."

Este prompt definió la arquitectura general. Claude propuso inicialmente usar React con Vite, pero lo redirigí a vanilla JS single-file para mantener la simplicidad del deploy.

### Prompt 2 — Algoritmo WHS
> "Implementa la fórmula completa del WHS para calcular Handicap Index. Necesito la tabla de subconjuntos completa (cuántos diferenciales usar según cuántas rondas hay), el cálculo del diferencial ajustado con slope y course rating, y manejo de casos borde como menos de 3 rondas o rondas sin datos de campo."

Claude generó el algoritmo correctamente pero inicialmente usó `Math.round()` para el resultado final. Según la especificación WHS, el HCP se **trunca** (no se redondea) a 1 decimal. Tuve que corregir esto manualmente con una función `truncate()` customizada.

### Prompt 3 — Event delegation
> "¿Cómo manejo los clicks en una SPA donde el contenido se regenera dinámicamente? No quiero perder los event listeners cada vez que renderizo una vista."

Claude sugirió event delegation en el contenedor `#app` con `data-action` attributes, lo cual fue una solución elegante que adopté. También sugirió usar MutationObserver como alternativa, pero eso habría agregado complejidad innecesaria.

### Prompt 4 — Consistencia en guardado de rondas
> "¿Qué pasa si el INSERT de los hoyos falla después de que ya inserté la ronda? Quiero mantener la base de datos consistente."

Claude sugirió usar una Supabase Function con transacción PostgreSQL. Para este proyecto eso era overkill, así que implementé un rollback manual: si el INSERT de hoyos falla, la app elimina la ronda huérfana con un DELETE inmediato.

---

## Limitaciones y alucinaciones de Claude encontradas

### 1. Redondeo vs truncamiento en WHS
**Problema:** Claude implementó `Math.round(hcp * 10) / 10` para el HCP final.
**Realidad:** El WHS especifica truncar, no redondear. Un HCP de 14.99 debe mostrarse como 14.9, no 15.0.
**Corrección:** Implementé `Math.floor(num * factor) / factor` manualmente.

### 2. Sugerencia de usar `sb_publishable_` como prefijo del anon key
**Problema:** En una iteración temprana, Claude sugirió que la anon key de Supabase comenzaba con `sb_publishable_`.
**Realidad:** Las anon keys de Supabase comienzan con `eyJ...` (son JWTs). El prefijo `sb_publishable_` no existe.
**Corrección:** Verifiqué en el dashboard de Supabase y usé el key correcto.

### 3. Propuesta de html2canvas para la tarjeta
**Problema:** Claude sugirió usar html2canvas para exportar la tarjeta del jugador a PNG.
**Realidad:** html2canvas tiene problemas conocidos con CORS en Safari iOS cuando hay imágenes externas, y agrega ~40KB de dependencia.
**Corrección:** Implementé el dibujo directamente con Canvas 2D, eliminando la dependencia y los problemas de compatibilidad.

### 4. Ordenamiento incorrecto del leaderboard
**Problema:** Claude ordenó el leaderboard de mayor a menor HCP.
**Realidad:** En golf, menor HCP = mejor jugador. El leaderboard debe ir de menor a mayor.
**Corrección:** Cambié el sort a `(a, b) => a.hcp - b.hcp` y moví los `null` al final.

---

## Autoevaluación

### #AlgorithmicStrategies
Considero que mi proyecto alcanza un **nivel 4 (Avanzado)**. El código está estructurado en módulos con responsabilidades delimitadas: el módulo HCP solo calcula, el módulo Data solo hace CRUD, el módulo UI solo renderiza. Los flujos alternativos están mapeados: manejo de errores en fetches, validación de formularios (email, password, putts ≤ golpes), estados de carga/vacío, y rollback manual en guardado de rondas. El algoritmo WHS implementa la tabla completa de subconjuntos con manejo de casos borde.

### #ComputationalTools
Considero que mi proyecto alcanza un **nivel 4 (Avanzado)**. El stack está desplegado correctamente en Vercel con deploy automático desde GitHub. El repositorio refleja un flujo iterativo con commits descriptivos por fase. El README documenta el stack con justificación técnica de cada herramienta frente a alternativas, los prompts clave que usé con Claude, y las limitaciones/alucinaciones que encontré y cómo las resolví.

### #Accountability
Usé Claude como copiloto de desarrollo, no como generador automático. Cada sugerencia fue evaluada críticamente: rechacé la propuesta de React (innecesario para single-file), corregí el truncamiento del HCP (Claude redondeaba), y preferí Canvas nativo sobre html2canvas (compatibilidad). Las decisiones de arquitectura y lógica de negocio fueron mías; Claude aceleró la implementación.

---

## Setup del proyecto

### Requisitos previos
1. Cuenta en [Supabase](https://supabase.com)
2. Cuenta en [Vercel](https://vercel.com)
3. Cuenta en [GitHub](https://github.com)

### Configuración de Supabase

Ejecutar el siguiente SQL en el editor de Supabase (SQL Editor):

```sql
-- Tabla de perfiles (extiende auth.users)
CREATE TABLE profiles (
  id UUID REFERENCES auth.users(id) ON DELETE CASCADE PRIMARY KEY,
  nombre TEXT NOT NULL,
  email TEXT NOT NULL,
  club TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tabla de rondas
CREATE TABLE rounds (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  course_id TEXT NOT NULL,
  fecha DATE NOT NULL,
  score_total INTEGER NOT NULL,
  putts_total INTEGER DEFAULT 0,
  diferencial REAL,
  slope REAL,
  course_rating REAL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tabla de hoyos (detalle por hoyo de cada ronda)
CREATE TABLE holes (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  round_id UUID REFERENCES rounds(id) ON DELETE CASCADE NOT NULL,
  hoyo_num INTEGER NOT NULL CHECK (hoyo_num BETWEEN 1 AND 18),
  golpes INTEGER NOT NULL CHECK (golpes >= 1),
  putts INTEGER DEFAULT 0 CHECK (putts >= 0),
  par INTEGER DEFAULT 4
);

-- Tabla de amistades
CREATE TABLE friendships (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  friend_id UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  status TEXT DEFAULT 'accepted' CHECK (status IN ('pending', 'accepted')),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, friend_id)
);

-- Índices para rendimiento
CREATE INDEX idx_rounds_user_fecha ON rounds(user_id, fecha DESC);
CREATE INDEX idx_holes_round ON holes(round_id);
CREATE INDEX idx_friendships_user ON friendships(user_id);
CREATE INDEX idx_friendships_friend ON friendships(friend_id);

-- Row Level Security (RLS)
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE rounds ENABLE ROW LEVEL SECURITY;
ALTER TABLE holes ENABLE ROW LEVEL SECURITY;
ALTER TABLE friendships ENABLE ROW LEVEL SECURITY;

-- Políticas RLS: cada usuario solo ve/modifica sus propios datos
CREATE POLICY "Users can view own profile" ON profiles FOR SELECT USING (auth.uid() = id);
CREATE POLICY "Users can update own profile" ON profiles FOR UPDATE USING (auth.uid() = id);
CREATE POLICY "Users can insert own profile" ON profiles FOR INSERT WITH CHECK (auth.uid() = id);

CREATE POLICY "Users can view own rounds" ON rounds FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "Users can insert own rounds" ON rounds FOR INSERT WITH CHECK (auth.uid() = user_id);
CREATE POLICY "Users can delete own rounds" ON rounds FOR DELETE USING (auth.uid() = user_id);

CREATE POLICY "Users can view own holes" ON holes FOR SELECT USING (
  round_id IN (SELECT id FROM rounds WHERE user_id = auth.uid())
);
CREATE POLICY "Users can insert own holes" ON holes FOR INSERT WITH CHECK (
  round_id IN (SELECT id FROM rounds WHERE user_id = auth.uid())
);
CREATE POLICY "Users can delete own holes" ON holes FOR DELETE USING (
  round_id IN (SELECT id FROM rounds WHERE user_id = auth.uid())
);

-- Amistades: ambos pueden ver
CREATE POLICY "Users can view own friendships" ON friendships FOR SELECT USING (
  auth.uid() = user_id OR auth.uid() = friend_id
);
CREATE POLICY "Users can insert friendships" ON friendships FOR INSERT WITH CHECK (auth.uid() = user_id);

-- Perfiles: amigos pueden ver perfiles de otros (para leaderboard)
CREATE POLICY "Friends can view friend profiles" ON profiles FOR SELECT USING (
  id IN (
    SELECT friend_id FROM friendships WHERE user_id = auth.uid() AND status = 'accepted'
    UNION
    SELECT user_id FROM friendships WHERE friend_id = auth.uid() AND status = 'accepted'
  )
);

-- Rondas: amigos pueden ver rondas de otros (para leaderboard/feed)
CREATE POLICY "Friends can view friend rounds" ON rounds FOR SELECT USING (
  user_id IN (
    SELECT friend_id FROM friendships WHERE user_id = auth.uid() AND status = 'accepted'
    UNION
    SELECT user_id FROM friendships WHERE friend_id = auth.uid() AND status = 'accepted'
  )
);
```

### Configuración del código

En `index.html`, reemplazar las constantes de configuración:

```javascript
const CONFIG = {
  SUPABASE_URL: 'https://TU_PROYECTO.supabase.co',    // ← tu URL
  SUPABASE_ANON_KEY: 'TU_ANON_KEY',                   // ← tu anon key
};
```

### Deploy en Vercel

1. Subir el repositorio a GitHub
2. Ir a [vercel.com/new](https://vercel.com/new) e importar el repositorio
3. Framework preset: `Other`
4. Build command: (dejar vacío)
5. Output directory: `.`
6. Deploy

---

## Licencia

Proyecto académico — Uso educativo.
