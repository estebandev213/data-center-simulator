# Simulador de data centers: crecimiento logístico de usuarios

Proyecto final de Ecuaciones Diferenciales · Ingeniería de Software · Grupo 2: Los que saben.

**Integrantes:** Esteban Villagarcia, Fernando Lizarraga y Leonardo Cuadros.

## Objetivo

Estimar cómo crece la demanda de solicitudes de una plataforma a medida que aumenta su número de usuarios activos semanales, compararla con la capacidad de un data center y explorar el momento de ampliación de servidores. Se contrasta la solución analítica de una ecuación logística con el método de Euler explícito.

## Ejecución

Abre `index.html` en un navegador moderno. No requiere instalación, servidor de aplicación, claves API ni conexión para cargar recursos externos. La escena 3D usa Three.js integrado en el HTML. Para servirlo localmente también puedes ejecutar `python -m http.server 8000` desde el repositorio y abrir `http://localhost:8000`.

## Modelo matemático

La ecuación diferencial es:

$$\frac{dU}{dt}=rU\left(1-\frac{U}{K}\right),\qquad U(0)=U_0.$$

| Variable o parámetro | Significado | Valor inicial |
|---|---|---|
| $t$ | Tiempo en semanas | 0 |
| $U(t)$ | Usuarios activos semanales, en miles | $U_0=100$ |
| $r$ | Tasa de adopción, en semana⁻¹ | 0.6 |
| $K$ | Techo de adopción, en miles de usuarios | 1000 |
| $h$ | Paso de Euler, en semanas | 1 |
| $a$ | Solicitudes/s por cada mil usuarios en hora punta | 0.12 |
| $q$ | Capacidad de cada servidor, en solicitudes/s | 12 |
| $N_0$ | Servidores iniciales | 6 |
| $N_R$ | Servidores de reserva | 5 |
| $t_A$ | Semana de ampliación | 4.5 |

El horizonte es de 12 semanas. Los valores son supuestos del escenario de simulación, no mediciones de un data center real.

### Solución por variables separables

Para $0<U<K$:

$$\left(\frac{1}{U}+\frac{1}{K-U}\right)dU=r\,dt.$$

Al integrar y aplicar la condición inicial:

$$\ln\left(\frac{U}{K-U}\right)=rt+B,$$

$$U(t)=\frac{K}{1+(K/U_0-1)e^{-rt}}.$$

### Método de Euler explícito

$$U_{n+1}=U_n+h_n\,rU_n\left(1-\frac{U_n}{K}\right).$$

Se parte de $U_0$ y se repite el cálculo hasta la semana 12. El último paso se acorta si es necesario. Entre nodos, la interfaz interpola linealmente los resultados de Euler. El primer paso con los parámetros iniciales produce 154 mil usuarios.

### Demanda, capacidad y exceso

- Demanda de punta: $D(t)=aU(t)$, en solicitudes/s.
- Capacidad: $C(t)=qN(t)$, donde $N(t)=N_0$ antes de la ampliación y $N(t)=N_0+N_R$ después, si está habilitada.
- Exceso de demanda: $E(t)=\max(0,D(t)-C(t))$.
- Margen disponible: $M(t)=\max(0,C(t)-D(t))$.
- Utilización: $\min(1,D(t)/C(t))$.

La ampliación modifica la capacidad, no la ecuación de adopción. La comparación permite observar cómo el error numérico puede cambiar la estimación de cuándo aparece una sobrecarga.

## Uso de la demo

1. Selecciona Separables o Euler para comparar los resultados.
2. Usa el control de tiempo o Reproducir para recorrer las semanas.
3. Modifica el paso de Euler, la tasa de adopción, el techo y los servidores en Parámetros.
4. Cambia la fecha de ampliación para comparar demanda, capacidad y exceso.
5. Abre Ver un paso de Euler para inspeccionar la pendiente, el cálculo y la diferencia con la solución exacta.
6. Explora la gráfica y los servidores interactivos; usa Restablecer escenario para volver a los valores iniciales.

## Organización del código

El archivo `index.html` es la versión autónoma distribuida del simulador. Contiene HTML, CSS, JavaScript empaquetado y Three.js. El núcleo matemático está al inicio del script integrado; los nombres siguientes corresponden al código entregado:

| Identificador | Responsabilidad |
|---|---|
| `Da` | Parámetros iniciales del escenario |
| `Ua` | Pendiente de la ecuación logística |
| `Di` | Solución analítica por separables |
| `nd` | Generación de los puntos del método de Euler |
| `Na` | Interpolación de los puntos de Euler |
| `id`, `sd` | Estimación del cruce de umbrales analítico y numérico |
| `rd` | Regímenes de capacidad según la ampliación |
| `Fa` | Consolidación de puntos, umbrales y períodos de exceso |
| `xr` | Cálculo de demanda, capacidad, utilización, margen y exceso |
| `gs`, `mr`, `Ia` | Actualización de parámetros, interfaz y explicación de Euler |

La versión proporcionada tiene JavaScript empaquetado/minificado; si existe el proyecto fuente sin minificar, conviene incorporarlo al repositorio para facilitar el mantenimiento y la evaluación del código. Se conserva íntegro el HTML original.

## Alcance de la maqueta local

La interfaz incluye una comparación de uno y dos trabajadores con 30 llegadas/s, basada en promedios de tres pruebas de cuatro segundos según la información mostrada en el simulador. Esa escala es independiente del modelo logístico; no constituye una validación empírica de la tasa de adopción ni de la capacidad supuesta por servidor. Los archivos de datos originales de las pruebas no fueron suministrados.

## Publicación en GitHub Pages

En el repositorio público, abrir Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save. El sitio utiliza `index.html` como entrada y `.nojekyll` para publicar directamente los archivos estáticos.

## Créditos

Three.js: copyright 2010–2025 Three.js Authors, licencia MIT (aviso incluido en el script original).
