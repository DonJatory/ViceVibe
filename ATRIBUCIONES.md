# ViceVibe Xbox 1.3 · Procedencia y avisos

ViceVibe es un proyecto independiente. Esta edición se distribuye para Windows x64. El nombre, el icono de la V, los gráficos de entrada, los ajustes web y los controles de mando se mantienen en las fuentes de esta edición. Las referencias a juegos, plataformas y productos identifican el entorno utilizado. No se declara afiliación, respaldo ni autorización de sus titulares.

## Mod original

La base es [gta6-tiktok-mod de dimovitus](https://github.com/dimovitus/gta6-tiktok-mod/tree/81de24846b9feb5e6bc358466a86fe1418df60c7). Se usaron el proyecto Rust, la integración del teléfono con Luau, la captura de WebView2 y la composición sobre la textura D3D12 del teléfono. Se conserva el [README del autor](https://github.com/dimovitus/gta6-tiktok-mod/blob/81de24846b9feb5e6bc358466a86fe1418df60c7/README.md) en el paquete como documento histórico. Sus cifras e instrucciones no describen pruebas de ViceVibe.

Se revisó el árbol de esa revisión y su contenido mediante Git. No se encontró un archivo de licencia ni una concesión explícita en el README, el manifiesto o las fuentes de esa revisión. No se asigna una licencia al mod por analogía con las bibliotecas. Los avisos de las dependencias se aplican a sus componentes correspondientes.

## Dependencias y entorno

- El teléfono muestra la [web de TikTok](https://www.tiktok.com/) en un WebView2. La cuenta, los permisos y las acciones siguen en el sitio. El paquete no incluye contenidos, cuentas ni la aplicación móvil de TikTok.
- VODKA, VISE, sus complementos, el juego, Windows, Direct3D y el [runtime de WebView2](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution) son componentes externos. No se distribuyen con este ZIP.
- El cargador de WebView2 sí se vincula de forma estática en MSVC. Se comprobó en el código de webview2-com-sys 0.38.2. Su [generador de enlaces](https://github.com/wravery/webview2-rs/blob/b74dc5e2b394044bea5191052868ce7a106c202c/crates/update-bindings/src/main.rs) indica Microsoft.Web.WebView2 1.0.3650.58. Se incluye el [aviso de Microsoft de esa versión](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.3650.58/License) por separado de la licencia MIT de las bibliotecas de Rust.
- Para los paquetes webview2-com se verificó la licencia de [los enlaces y el contenedor](https://github.com/wravery/webview2-rs/blob/b74dc5e2b394044bea5191052868ce7a106c202c/LICENSE) y [las macros](https://github.com/wravery/webview2-rs/blob/dffa41a8a46d3f5565eefbff2de57d38d399f158/LICENSE) en las revisiones declaradas en los paquetes locales.
- [AVISOS.txt](AVISOS.txt) enumera las 21 dependencias directas y transitivas de Cargo para Windows x64, incluidas las de compilación. Reproduce los avisos MIT, los de Apache 2.0 cuando el paquete ofrece esa opción, Unicode y el del cargador. El inventario procede de Cargo.lock y cargo metadata --frozen. Las bibliotecas no otorgan derechos sobre el proyecto original.
- Rust, las herramientas de Windows, Luau CLI, Edge, Node.js y Playwright se usaron para compilar, verificar o simular. No se incluye su instalación. No se incorpora material de la historia promocional.

