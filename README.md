# GIFs App

Una aplicación web para buscar y explorar GIFs utilizando la API de Giphy. Construida con React, TypeScript y Vite.

## Características

- 🔍 Búsqueda de GIFs por términos
- 📚 Historial de búsquedas previas (máximo 8)
- 🎨 Interfaz moderna y responsiva
- ⚡ Desarrollada con Vite para un rendimiento óptimo
- 🛡️ TypeScript para mayor seguridad y mantenibilidad

## Tecnologías Utilizadas

- **React 19** - Biblioteca para interfaces de usuario
- **TypeScript** - Superset de JavaScript con tipado estático
- **Vite** - Herramienta de construcción rápida
- **Axios** - Cliente HTTP para llamadas a la API
- **Giphy API** - Servicio de GIFs

## Instalación

1. Clona el repositorio:
   ```bash
   git clone <url-del-repositorio>
   cd react-ts-gifs
   ```

2. Instala las dependencias:
   ```bash
   pnpm install
   ```

3. Crea un archivo `.env` en la raíz del proyecto y agrega tu clave de API de Giphy:
   ```
   VITE_GIPHY_API_KEY=tu_clave_api_aqui
   ```

   Puedes obtener una clave gratuita en [Giphy Developers](https://developers.giphy.com/).

## Scripts Disponibles

- `pnpm dev` - Inicia el servidor de desarrollo
- `pnpm build` - Construye la aplicación para producción
- `pnpm lint` - Ejecuta ESLint para verificar el código
- `pnpm preview` - Vista previa de la build de producción

## Estructura del Proyecto

```
src/
├── gifs/
│   ├── actions/
│   │   └── get-gifs-by-query.action.ts
│   ├── api/
│   │   └── giphy.api.ts
│   ├── components/
│   │   ├── GifList.tsx
│   │   └── PreviousSearches.tsx
│   └── interfaces/
│       ├── gif.interface.ts
│       └── giphy.response.ts
├── shared/
│   └── components/
│       ├── CustomHeader.tsx
│       └── SearchBar.tsx
├── mock-data/
│   └── gifs.mock.ts
├── GifsApp.tsx
├── index.css
├── main.tsx
└── vite-env.d.ts
```

## Uso

1. Ejecuta `pnpm dev` para iniciar el servidor de desarrollo
2. Abre tu navegador en `http://localhost:5173`
3. Ingresa un término de búsqueda en la barra de búsqueda
4. Explora los GIFs resultantes
5. Haz clic en búsquedas previas para repetir búsquedas

## Contribución

Si deseas contribuir a este proyecto:

1. Haz un fork del repositorio
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. Haz commit de tus cambios (`git commit -am 'Agrega nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

## Licencia

Este proyecto está bajo la Licencia MIT.
    ...reactDom.configs.recommended.rules,
  },
})
```
