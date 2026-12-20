# Agent Canvas con OmniRoute en laboratorio

Esta variante conserva la configuración probada en el piloto anterior con Agent Canvas 1.15.0 y OmniRoute 3.8.49. Se destina a un laboratorio separado. La flota principal sigue el [despliegue con LiteLLM](despliegue.md).

## Perfil de Canvas

En **Settings → LLM → Advanced**, configura estos campos cuando Canvas y OmniRoute compartan la red Docker del laboratorio.

| Campo | Valor |
| --- | --- |
| Autenticación | Clave de API local dedicada a Canvas |
| Modelo personalizado | `openai/<ID exacto publicado por OmniRoute>` |
| URL base | `http://omniroute:20128/v1` si el servicio Docker se llama `omniroute` |
| API Mode, en la pestaña All | `chat` |
| Capability Overrides, en la pestaña All | `{"supports_responses_api": false}` |

Dentro del contenedor, `localhost` apunta al propio Canvas. La URL usa el nombre del servicio de OmniRoute en la red compartida. En las versiones del piloto, `auto` podía elegir `/v1/responses`. El modo `chat` conserva la ruta `/v1/chat/completions` usada para verificar el modelo.

## Verificación

1. Comprueba en OmniRoute el ID exacto y crea una clave local dedicada a Canvas.
2. Desde Canvas, ejecuta una consulta de solo lectura con datos ficticios.
3. En OmniRoute, confirma que la petición llegó al proveedor y modelo esperados. Registra versiones, fecha y consumo.
4. Ante un error de conexión, comprueba la red Docker y el nombre del servicio. Ante un error de autenticación, comprueba la clave local. Si el modelo no aparece, revisa el identificador exacto.

Ingresa las credenciales desde la interfaz del laboratorio. Mantén el laboratorio en una red privada y revalida el perfil al cambiar de versión.
