# Boda Jardín: invitación digital de boda (demo)

Invitación web de una sola página con estilo **jardín elegante**: verde olivo, salvia, marfil y dorado. Todos los datos son ficticios (novios "Valeria & Andrés", Hacienda Los Olivos, Querétaro, 18 de septiembre de 2027).

## Qué incluye

- Intro con sobre y sello de cera: al tocarlo se abre, sale la tarjeta y caen pétalos
- Portada a pantalla completa con foto, nombres y fecha
- Versículo y padres de los novios
- Cuenta regresiva en vivo y botón "Agendar fecha" (.ics)
- Nuestra historia: foto en arco y línea del tiempo de la pareja
- Ceremonia y recepción con botón "Cómo llegar" (Google Maps)
- Itinerario del día
- Banner con frase sobre foto (efecto parallax)
- Padrinos
- Galería con visor a pantalla completa (deslizar en celular, flechas en escritorio)
- Código de vestimenta con paleta sugerida
- Mesa de regalos, lluvia de sobres (CLABE) y hospedaje, con botones para copiar
- Aviso de evento solo para adultos
- Pase personalizado y **confirmación de asistencia por WhatsApp** (asistencia, número de personas, restricción alimentaria y mensaje), con pantalla de agradecimiento
- Hashtag para compartir fotos
- Música romántica tipo caja musical generada en el navegador (sin archivos de audio)

## Personalizar para un cliente

1. Edita el objeto `CONFIG` al final de `index.html` (novios, fecha, número de WhatsApp, pases por defecto).
2. Cambia los textos de cada sección directamente en el HTML (padres, historia, padrinos, lugares, horarios, regalos).
3. Reemplaza las fotos en `img/` usando los mismos nombres:
   - `portada.jpg`: foto vertical para la portada
   - `historia.jpg`: foto para el arco de "Nuestra historia"
   - `ceremonia.jpg`, `recepcion.jpg`: encabezados de las tarjetas de evento
   - `banner.jpg`: foto horizontal para la frase
   - `galeria-1.jpg` … `galeria-6.jpg`
   - `intro.jpg`: fondo difuminado del sobre
   - `og.jpg`: vista previa al compartir en WhatsApp. Al publicar, pon la URL completa en `og:image`.

## Pases personalizados por invitado

Agrega parámetros al enlace:

```
https://tu-dominio.com/?invitado=Familia%20Pérez&pases=3
```

## Usar una canción real

Pon `musica: false` en `CONFIG` y agrega un `<audio>` con tu archivo MP3, o cambia el módulo `Music` para reproducirlo.

## Créditos de las fotos (demo)

Todas las fotos son de [Pexels](https://www.pexels.com/), bajo la [Licencia de Pexels](https://www.pexels.com/license/). Son solo para el demo: en cada invitación vendida, cámbialas por las fotos del cliente.

| Archivo | Foto en Pexels |
|---|---|
| portada.jpg | https://www.pexels.com/photo/3014856/ |
| historia.jpg, og.jpg | https://www.pexels.com/photo/2253870/ |
| banner.jpg | https://www.pexels.com/photo/2959192/ |
| intro.jpg | https://www.pexels.com/photo/37890462/ |
| ceremonia.jpg | https://www.pexels.com/photo/3585798/ |
| recepcion.jpg | https://www.pexels.com/photo/2788488/ |
| galeria-1.jpg | https://www.pexels.com/photo/1730877/ |
| galeria-2.jpg | https://www.pexels.com/photo/265722/ |
| galeria-3.jpg | https://www.pexels.com/photo/1043902/ |
| galeria-4.jpg | https://www.pexels.com/photo/1488315/ |
| galeria-5.jpg | https://www.pexels.com/photo/20645194/ |
| galeria-6.jpg | https://www.pexels.com/photo/1024993/ |
