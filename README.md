# EcoTrack

Una cosa es lo que marca el medidor y otra lo que consumiste desde la última lectura. EcoTrack permite registrar cualquiera de los dos datos y comparar el consumo de electricidad, agua y gas con las metas de la casa.

## Qué hace con las lecturas

Si hace diez días el medidor marcaba **1,200 kWh** y hoy marca **1,240 kWh**, consumiste **40 kWh**. Puedes introducir el nuevo total o indicar que consumiste 40. En ambos casos el panel guarda 1,240 como lectura acumulada.

El [panel de Vue](index.html) toma la diferencia entre las dos últimas lecturas de cada servicio. Si han pasado menos de 28 días, calcula un ritmo diario y lo proyecta a 30 días. En el ejemplo serían 120 kWh. Para intervalos de 28 días o más muestra la diferencia observada. La proyección sirve como referencia y depende de que mantengas un ritmo parecido.

También puedes revisar el historial, cambiar de servicio en la gráfica y ajustar los objetivos por separado. La electricidad se registra en kWh, el agua en m³ y el gas en litros.

## Qué necesitas para probarlo

Este proyecto académico incluye el cliente web. Usa Vue y Chart.js desde el navegador, con autenticación y almacenamiento en Supabase.

1. Prepara una instancia de prueba con tablas compatibles con las consultas de [acceso](login.html) y del [panel](index.html). El perfil se guarda en `profiles`, los medidores en `meters`, las lecturas en `readings` y las metas en `goals`.
2. Copia [config.example.js](config.example.js) a `config.js` y completa la URL y la clave pública del proyecto. Configura el acceso a los datos por usuario en Supabase.
3. Con Python 3, inicia el servidor desde esta carpeta y abre [el acceso local](http://127.0.0.1:8080/login.html).

```sh
python -m http.server 8080 --bind 127.0.0.1
```

<details>
<summary>English overview</summary>

EcoTrack accepts either a cumulative meter reading or the amount consumed since the last reading. It derives usage from consecutive values, estimates a 30-day total for short intervals and compares household utilities with individual goals. The Vue client requires a separate Supabase project.

</details>
