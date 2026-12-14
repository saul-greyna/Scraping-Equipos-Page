# Scraping Equipos Page

> Herramienta de rastreo de posiciones SERP en Google para páginas de productos, utilizando Google Search Console y Playwright.

[![GitHub issues](https://img.shields.io/github/issues/saul-greyna/Scraping-Equipos-Page?style=flat-square)](https://github.com/saul-greyna/Scraping-Equipos-Page/issues)
[![GitHub stars](https://img.shields.io/github/stars/saul-greyna/Scraping-Equipos-Page?style=flat-square)](https://github.com/saul-greyna/Scraping-Equipos-Page/stargazers)
[![GitHub license](https://img.shields.io/github/license/saul-greyna/Scraping-Equipos-Page?style=flat-square)](https://github.com/saul-greyna/Scraping-Equipos-Page/blob/main/LICENSE)

---

## Tabla de contenidos

- [Acerca del proyecto](#acerca-del-proyecto)
- [Características](#características)
- [Tecnologías](#tecnologías)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Requisitos previos](#requisitos-previos)
- [Instalación](#instalación)
- [Uso](#uso)
- [ Contribución](#contribución)
- [Licencia](#licencia)

---

## Acerca del proyecto

**Scraping Equipos Page** es una herramienta SEO que rastrea las posiciones de una página de producto específica en los resultados de búsqueda de Google. Obtiene las palabras clave que generan tráfico desde Google Search Console y luego verifica manualmente en qué posición aparece la página para cada keyword.

El sitio objetivo es `equiposdeseguridadmexico.com` (específicamente la página `overol-forestal-tb-ov/`).

---

## Características

- **Autenticación OAuth2** con Google Search Console para obtener keywords reales
- **Rastreo SERP** con Playwright (navegador Chromium) buscando hasta 10 páginas de resultados
- **Detección de CAPTCHA** con espera de 90 segundos para resolución manual en la primera búsqueda
- **Exportación JSON** con archivos de ranking históricos por categoría de producto
- **Datos persistentes** del navegador en `chrome-data/` para mantener sesiones autenticadas

---

## Tecnologías

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| Node.js | ≥ 18 | Runtime |
| Playwright | ^1.60.0 | Automatización de navegador para rastreo SERP |
| googleapis | ^171.4.0 | API de Google Search Console |
| dotenv | ^17.4.2 | Variables de entorno |
| open | ^11.0.0 | Abrir navegador para flujo OAuth |

---

## Estructura del proyecto

```
Scraping Equipos Page/
├── credentials.json              # Credenciales Google API (gitignored)
├── oauth.json                    # Configuración OAuth (gitignored)
├── token.json                    # Token OAuth (gitignored)
├── package.json
├── scripts/
│   ├── auth.js                   # Flujo de autenticación OAuth2
│   └── run.js                    # Punto de entrada principal
├── app/
│   ├── gsc/
│   │   └── searchConsole.js      # Cliente de Google Search Console
│   ├── scraper/
│   │   └── googleScraper.js      # Rastreador SERP con Playwright
│   ├── ranking/                  # Archivos JSON de ranking por categoría
│   │   ├── cantinplora/
│   │   ├── collarin/
│   │   ├── extintores/
│   │   ├── gabinetes/
│   │   ├── granadas/
│   │   ├── guantes/
│   │   ├── hacha/
│   │   ├── palas/
│   │   ├── pantalon bombero/
│   │   └── señaleticas/
│   └── rankingSave/
│       └── saveRanking.js        # Guarda resultados como JSON
└── chrome-data/                  # Datos persistentes del navegador (gitignored)
```

---

## Requisitos previos

- Node.js ≥ 18
- npm
- Cuenta de Google con acceso a Search Console para el dominio objetivo
- Credenciales de Google API (OAuth2)
- Conexión a internet

---

## Instalación

```bash
# Clonar el repositorio
git clone https://github.com/saul-greyna/Scraping-Equipos-Page.git
cd "Scraping Equipos Page"

# Instalar dependencias
npm install
```

---

## Uso

### 1. Autenticación (primera vez)

```bash
node scripts/auth.js
```

Esto abrirá un navegador para completar el flujo de autenticación OAuth2 con Google. El token se guardará automáticamente.

### 2. Ejecutar el rastreo

```bash
node scripts/run.js
```

**Nota:** La primera búsqueda tiene una espera de 90 segundos para resolver CAPTCHAs manualmente.

### Salida

Los resultados se guardan como archivos JSON timestamped en `app/ranking/`, organizados por categoría de producto.

Estructura del resultado:

```json
{
  "url": "https://equiposdeseguridadmexico.com/overol-forestal-tb-ov/",
  "keywords": [
    {
      "keyword": "overol forestal",
      "position": 3,
      "found": true,
      "searchedPages": 1
    }
  ],
  "timestamp": "2026-09-15T10:30:00.000Z"
}
```

---

## Desarrollo con Docker

La imagen oficial de Playwright ya incluye Chromium y sus dependencias del sistema.

```bash
# La primera vez instala las dependencias npm y ejecuta el rastreo
docker compose run --rm app node scripts/run.js

# Otros comandos puntuales
docker compose run --rm app node scripts/auth.js
```

No hay un servicio permanente: son scripts que terminan al finalizar y escriben sus resultados en el bind mount del repositorio. Si un flujo exige abrir un navegador interactivo para autenticarte, ejecútalo en el host.

## Contribución

Las contribuciones son bienvenidas. Para cambios grandes, por favor abre un issue primero.

1. Haz fork del repositorio
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. Haz commit de tus cambios (`git commit -m 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

---

## Licencia

Distribuido bajo la licencia MIT. Consulta `LICENSE` para más información.

---

**Desarrollado por [Saul Greyna](https://github.com/saul-greyna)**
