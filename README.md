# ToDo List App

<!-- Mejoras del README por @DMsuDev -->

**Español** · [English](README.en.md)

Aplicación web fullstack para gestión de tareas con autenticación de usuarios. Permite crear, editar, completar y eliminar tareas personales.

Este proyecto es parte de mi portafolio personal y está diseñado para demostrar mis habilidades en desarrollo web fullstack, incluyendo la creación de `APIs REST` con `Django` y el desarrollo de interfaces de usuario con `React`.

[Abrir la aplicación](https://fullstack-todolist.pages.dev/) · [Ver la captura sin iniciar sesión](frontend/public/Screenshot.png)

La aplicación abre en la pantalla de inicio de sesión. La captura de abajo muestra el espacio de trabajo de tareas sin necesidad de crear una cuenta.

<p align="center">
  <img src="frontend/public/Screenshot.png" alt="Captura de la app" width="700">
</p>

## Características

- **Autenticación segura** Registro e inicio de sesión con JWT (access + refresh tokens)
- **Gestión completa de tareas** Crear, editar, completar y eliminar en tiempo real `(CRUD)`
- **Control de estado** Marcar tareas como completadas o no completadas
- **Grupos de tareas** Organizar tareas en pestañas personalizadas con colores
- **Asistente IA** Sugerencias de tareas con IA integrada (OpenRouter / LLM)
- **Rutas protegidas** Acceso exclusivo para usuarios autenticados
- **Validación robusta** Formularios validados con esquemas `Zod`
- **Diseño responsive** Interfaz adaptable con `Tailwind CSS` en todos los dispositivos
- **Estado global** Manejo eficiente con `Zustand`
- **Documentación API** Swagger UI y ReDoc auto-generados con `drf-spectacular`

## Estructura del proyecto

```graph
FullStack-TodoList/
├── Makefile               # Automatización de tareas (make help)
├── backend/               # API REST con Django
│   ├── config/            # Configuración principal
│   │   └── settings/      # Settings por entorno (development / production)
│   ├── apps/
│   │   ├── accounts/      # Autenticación y usuarios
│   │   ├── assistant/     # Asistente IA
│   │   ├── core/          # Utilidades compartidas
│   │   └── tasks/         # App de tareas (models, views, serializers)
│   └── scripts/           # Scripts de build y utilidades
├── frontend/              # App React
│   └── src/
│       ├── api/           # Cliente HTTP (Axios)
│       ├── components/    # Componentes reutilizables
│       ├── layouts/       # Layouts de página
│       ├── pages/         # Páginas principales
│       ├── store/         # Zustand store
│       └── utils/         # Esquemas Zod
└── scripts/               # Scripts de setup del entorno
```

## Tecnologías

### Frontend

![Frontend Stack](https://skillicons.dev/icons?i=react,vite,tailwind)

| Tecnología            | Uso                       |
| --------------------- | ------------------------- |
| React 19              | Interfaz de usuario       |
| Vite                  | Build tool y dev server   |
| Tailwind CSS 4        | Estilos                   |
| Zustand               | Estado global             |
| React Router 7        | Navegación                |
| React Hook Form + Zod | Validación de formularios |
| Axios                 | Cliente HTTP              |

### Backend

![Backend Stack](https://skillicons.dev/icons?i=django,python,postgresql)

| Tecnología            | Uso               |
| --------------------- | ----------------- |
| Django 6              | Framework backend |
| Django REST Framework | API REST          |
| SQLite / PostgreSQL   | Base de datos     |

## Instalación

### Con Makefile (recomendado)

```bash
make build-venv        # Crear entorno virtual e instalar dependencias
make migrate           # Aplicar migraciones
make runserver         # Iniciar backend en http://localhost:8000
make frontend-install  # Instalar dependencias del frontend
make frontend-dev      # Iniciar frontend en http://localhost:5173
```

> Ejecuta `make help` para ver todos los comandos disponibles.

### Manual

<details>
<summary><strong>Backend</strong></summary>

<br>

1 - Entrar al directorio y crear/activar el entorno virtual

```bash
cd backend
python -m venv .venv

source .venv/bin/activate # Linux/macOS
.venv\Scripts\Activate.ps1 # Windows
```

2 - Instala las dependencias

```bash
pip install -e "../[dev]"
```

3 - Aplicar las migraciones

```bash
python manage.py migrate
```

4 - Iniciar el servidor

```bash
python manage.py runserver
```

El servidor estará disponible en http://localhost:8000

</details>

<details>
<summary><strong>Frontend</strong></summary>

<br>

1 - Entrar al directorio e instalar dependencias

```bash
cd frontend
npm install
```

2 - Inicia el servidor de desarrollo

```bash
npm run dev
```

La aplicación estará disponible en http://localhost:5173

</details>

### Cambiar entorno de Django

Por defecto se usa `development`. Para cambiar a producción:

```bash
# Vía Makefile
make runserver DJANGO_ENV=production

# Manual (Linux/macOS)
export DJANGO_SETTINGS_MODULE=config.settings.production

# Manual (Windows PowerShell)
$env:DJANGO_SETTINGS_MODULE = "config.settings.production"
```

## Deploy en Producción

<details>
<summary><strong>Backend en Render</strong></summary>

### Configuración del servicio

| Propiedad     | Valor                                                        |
| ------------- | ------------------------------------------------------------ |
| Root          | `backend/`                                                   |
| Build command | `./scripts/build_backend.sh`                                 |
| Start command | `gunicorn config.wsgi:application --bind 0.0.0.0:$PORT` |

### Variables de entorno

| Variable                 | Valor                                                          |
| ------------------------ | -------------------------------------------------------------- |
| `DJANGO_SETTINGS_MODULE` | `config.settings.production`                                   |
| `SECRET_KEY`             | `tu-clave-secreta-muy-larga`                                   |
| `DEBUG`                  | `False`                                                        |
| `DATABASE_URL`           | `postgresql://usuario:contraseña@db.supabase.co:5432/postgres` |
| `ALLOWED_HOSTS`          | `tu-backend.onrender.com`                                      |
| `CORS_ALLOWED_ORIGINS`   | `https://tu-frontend.pages.dev`                                |
| `CSRF_TRUSTED_ORIGINS`   | `https://tu-backend.onrender.com`                              |

> Tip: Puedes usar `render.yaml` en la raíz del proyecto para automatizar la configuración

</details>

<details>
<summary><strong>Base de datos en Supabase</strong></summary>

### Configuración de la base de datos

Para la base de datos, utilizaremos Supabase, que ofrece una solución PostgreSQL gestionada y fácil de integrar con Render.

1. Crea un nuevo proyecto en [Supabase](https://supabase.com)
2. Obtén la URL de conexión PostgreSQL desde **Settings > Database**
3. Copia la URL en la variable `DATABASE_URL` de tu servicio Render
4. Las migraciones se ejecutan automáticamente en `build.sh`

```bash
python manage.py migrate  # Se ejecuta en el build
```

</details>

<details>
<summary><strong>Frontend en Cloudflare Pages</strong></summary>

#### Configuración del proyecto

| Propiedad        | Valor           |
| ---------------- | --------------- |
| Project root     | `frontend/`     |
| Build command    | `npm run build` |
| Output directory | `dist`          |

#### Variables de entorno

| Variable       | Valor                                  |
| -------------- | -------------------------------------- |
| `VITE_API_URL` | `https://tu-backend.onrender.com/api/` |

#### Soporte para rutas SPA

El archivo `frontend/public/_redirects` está configurado para redirigir todas las rutas a `index.html`, permitiendo que React Router maneje la navegación.

```bash
/* /index.html 200
```

</details>

## Testing

<details>
<summary><strong> Backend Testing</strong></summary>

El backend usa **pytest** y **pytest-django** para pruebas unitarias e integración.

### Ejecutar pruebas

```bash
# Ejecutar todas las pruebas del backend
source .venv/bin/activate
pytest backend/apps/tasks/tests/ -v

# Ejecutar pruebas con cobertura
pytest backend/apps/tasks/tests/ --cov=backend/apps/tasks --cov-report=html

# Ejecutar pruebas de un archivo específico
pytest backend/apps/tasks/tests/test_models.py -v

# Ejecutar tests que coincidan con un patrón
pytest backend/apps/tasks/tests/ -k "test_creation" -v
```

### Estructura de pruebas del backend

```tree
backend/apps/tasks/
├── tests/
│   ├── __init__.py
│   ├── test_models.py       # Pruebas de modelos (22 tests)
│   ├── test_serializers.py  # Pruebas de serializers (18 tests)
│   └── test_views.py        # Pruebas de endpoints API (30 tests)
├── models.py
├── serializers.py
└── views.py
```

### Cobertura de pruebas - Backend

La suite completa del backend pasó **77 pruebas** y obtuvo **55 % de cobertura global** el 22 de noviembre de 2026. Esta cifra incluye módulos todavía sin pruebas, como el asistente de IA y la configuración de producción.

Informe de cobertura completo: `/htmlcov/index.html`

En GitHub Actions, descarga el artefacto `backend-coverage-<SHA del commit>` de la ejecución correspondiente; incluye el informe HTML y `backend/coverage.xml`.

### Ejemplo de prueba (Backend)

```python
from django.test import TestCase
from django.contrib.auth.models import User
from apps.tasks.models import Task

class TaskModelTests(TestCase):
    def setUp(self):
        self.user = User.objects.create_user(
            username="testuser",
            email="test@example.com",
            password="testpass123"
        )

    def test_task_creation(self):
        """Verifica que se puede crear una tarea correctamente"""
        task = Task.objects.create(
            title="Test Task",
            description="Test Description",
            user=self.user
        )
        self.assertEqual(task.title, "Test Task")
        self.assertFalse(task.completed)
```

</details>
<details>
<summary><strong>Frontend Testing</strong></summary>

El frontend usa **Vitest** para pruebas unitarias de componentes React.

### Ejecutar pruebas del frontend

```bash
cd frontend

# Ejecutar todas las pruebas
npm run test:run

# Ejecutar pruebas en modo watch (re-ejecuta al cambiar archivos)
npm run test

# Ejecutar con cobertura
npm run test:run

# Ejecutar tests que coincidan con un patrón
npm run test:run -- -t "TaskCard"
```

### Estructura de pruebas del frontend

```tree
frontend/src/
├── components/
│   └── __tests__/
│       ├── TaskCard.test.jsx      # Pruebas del componente TaskCard (9 tests)
│       └── Spinner.test.jsx       # Pruebas del componente Spinner (6 tests)
└── utils/
    └── __tests__/
        └── schema.test.js         # Pruebas de validación Zod (15 tests)
```

### Cobertura de pruebas - Frontend

La ejecución del 22 de noviembre de 2026 pasó **30 pruebas**. En los tres archivos fuente importados por la suite, la cobertura fue: instrucciones 93.33 % (42/45), ramas 90.24 % (37/41), funciones 80 % (8/10) y líneas 92.1 % (35/38).

La cobertura de Vitest incluye solo los archivos importados por estas pruebas; no representa la cobertura de toda la aplicación React.

Informe de cobertura: `/frontend/coverage/index.html`

En GitHub Actions, descarga el artefacto `frontend-coverage-<SHA del commit>` de la ejecución correspondiente; incluye el informe HTML y `lcov.info`.

### Ejemplo de prueba (Frontend)

```typescript
import { describe, it, expect } from 'vitest'
import { render, screen } from '@testing-library/react'
import { TaskCard } from '../TaskCard'

describe('TaskCard Component', () => {
  it('renders task title correctly', () => {
    const task = {
      id: 1,
      title: 'Test Task',
      completed: false
    }

    render(<TaskCard task={task} />)
    expect(screen.getByText('Test Task')).toBeInTheDocument()
  })

  it('shows completed state', () => {
    const task = {
      id: 1,
      title: 'Completed Task',
      completed: true
    }

    render(<TaskCard task={task} />)
    const checkbox = screen.getByRole('checkbox')
    expect(checkbox).toBeChecked()
  })
})
```

### Configuración de Vitest

El archivo `frontend/vitest.config.ts` incluye:

```typescript
export default defineConfig({
  test: {
    globals: true,
    environment: 'happy-dom',
    setupFiles: ['./src/test/setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html', 'lcov'],
    },
  },
})
```

</details>

### Resumen de Pruebas

| Stack | Framework | Pruebas aprobadas | Cobertura medida |
|-------|-----------|-------------------|------------------|
| Backend completo | pytest | 77 | 55 % |
| Archivos frontend importados por las pruebas | Vitest | 30 | 93.33 % de instrucciones |

Resultados locales del 22 de noviembre de 2026. La cobertura frontend se limita a los archivos importados por la suite; la cobertura backend es global.

## API Endpoints

> Documentación interactiva disponible en `/api/docs/` (Swagger) y `/api/redoc/` (ReDoc)

| Método | Endpoint                | Descripción                  |
| ------ | ----------------------- | ---------------------------- |
| POST   | `/api/users/`           | Registro de usuario          |
| GET    | `/api/users/me/`        | Datos del usuario actual     |
| POST   | `/api/token/`           | Obtener tokens JWT (login)   |
| POST   | `/api/token/refresh/`   | Refrescar access token       |
| GET    | `/api/tasks/`           | Listar tareas                |
| POST   | `/api/tasks/`           | Crear tarea                  |
| PUT    | `/api/tasks/{id}/`      | Actualizar tarea             |
| DELETE | `/api/tasks/{id}/`      | Eliminar tarea               |
| GET    | `/api/groups/`          | Listar grupos                |
| POST   | `/api/groups/`          | Crear grupo                 |
| PATCH  | `/api/groups/{id}/`     | Actualizar grupo            |
| DELETE | `/api/groups/{id}/`     | Eliminar grupo              |
| PATCH  | `/api/groups/reorder/`   | Reordenar grupos            |
| POST   | `/api/ai/suggest-task/` | Sugerencia de tarea con IA   |
| GET    | `/api/schema/`          | Esquema OpenAPI              |
| GET    | `/api/docs/`            | Swagger UI                   |
| GET    | `/api/redoc/`           | ReDoc                        |

## Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.

> En colaboración con [@DMsuDev](https://github.com/DMsuDev)
