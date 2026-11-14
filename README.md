# Mis Apps Inspector

**Mis Apps Inspector** es una aplicación web multilingüe diseñada para mostrar las políticas de privacidad y los términos de servicio de una aplicación en múltiples idiomas. La interfaz permite a los usuarios seleccionar su idioma preferido para leer las políticas y los términos en su idioma nativo.

## 📱 Características

- **Soporte multilingüe**: Más de 20 idiomas disponibles para políticas de privacidad y términos de servicio.
- **Animación Lottie**: Un logo animado interactivo en la página principal.
- **Diseño responsive**: La interfaz se adapta a diferentes tamaños de pantalla.
- **Navegación intuitiva**: Separación clara entre políticas de privacidad y términos del servicio.

## 🌐 Idiomas admitidos

Las políticas y términos están disponibles en los siguientes idiomas:

| Código | Idioma |
|--------|--------|
| `es` | Español |
| `en` | English |
| `fr` | Français |
| `pt` | Portugués |
| `ru` | Ruso |
| `ja` | Japonés |
| `ko` | Coreano |
| `zh_Hans` | Chino (Simplificado) |
| `zh_Hant` | Chino (Tradicional) |
| `ar` | Árabe |
| `bn` | Bengalí |
| `ur` | Urdu |
| Y más...

## 🛠️ Tecnologías utilizadas

- **HTML5** - Estructura de la aplicación
- **CSS3** - Estilos y diseño visual (`assets/css/style.css`)
- **JavaScript** - Funcionalidad y interactividad (`assets/js/script.js`)
- **Lottie Web** - Animaciones vectoriales (`https://cdnjs.cloudflare.com/ajax/libs/lottie-web/5.12.0/lottie.min.js`)
- **JSON de configuración** - Configuración del formulario (`assets/js/form_config.json`)

## 📂 Estructura del proyecto

```
Mis-apps-inspector-main/
├── index.html               # Página principal
├── app-ads.txt              # Archivo de anuncios
├── script.js                # Script cliente (raíz)
├── assets/
│   ├── css/
│   │   └── style.css        # Estilos CSS
│   ├── imgs/
│   │   ├── logo.png
│   │   ├── logo.svg
│   │   └── Mis-apps.png
│   └── js/
│       ├── form_config.json # Configuración del formulario
│       ├── logo.json         # Animación Lottie
│       └── script.js        # Script principal
├── pages/
│   ├── policy/              # Políticas de privacidad por idioma
│   │   ├── privacy_policy_es.html
│   │   ├── privacy_policy_en.html
│   │   └── ... (otros idiomas)
│   └── terms/               # Términos del servicio por idioma
│       ├── terminos_es.html
│       ├── terminos_en.html
│       └── ... (otros idiomas)
├── assets/images/logo.png   # Icono de la aplicación
└── assets/
    ├── css/
    ├── imgs/
    └── js/
```

## ▶️ Cómo ejecutar

1. Clona este repositorio o descarga los archivos.
2. Abre `index.html` en cualquier navegador web moderno.
   - O utiliza la extensión *Live Server* de VS Code para una experiencia de desarrollo completa.
3. Selecciona el idioma deseado desde el menú inicial para ver las políticas de privacidad o los términos de servicio.

## 📄 Licencias

Actualmente no se ha definido una licencia específica para este proyecto. Si planeas usarlo o modificarlo, por favor consulta con el autor.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Si deseas agregar nuevos idiomas, mejorar el diseño o corregir errores, por favor:

1. Haz un fork del proyecto.
2. Crea una rama con tu nueva funcionalidad (`git checkout -b feature/nueva-funcionalidad`).
3. Commit tus cambios (`git commit -m 'Añadir nueva funcionalidad'`).
4. Push a la rama (`git push origin feature/nueva-funcionalidad`).
5. Abre un Pull Request.

---

Desarrollado con ❤️ para facilitar el acceso a políticas de privacidad y términos de servicio en múltiples idiomas.