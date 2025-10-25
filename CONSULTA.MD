# Cuestionario: Frameworks de CSS y Metodología BEM

*A continuación, responde cada una de las siguientes preguntas. Recuerda hacer un commit por cada pregunta principal que completes.*

### Pregunta 1: Fundamentos de los Frameworks de CSS

* **1.1.** ¿Qué es un **Framework de CSS**? Explícalo con una analogía del mundo real que no sea de programación (por ejemplo, un kit de bloques de construcción, una plantilla para dibujar, etc.) para facilitar su comprensión.
* **1.2.** ¿Qué problemas principales vienen a solucionar los frameworks de CSS en el desarrollo web? Menciona y explica al menos dos ventajas clave de utilizarlos.

1.1. Un Framework de CSS es una colección de herramientas, reglas y componentes predefinidos que facilitan el diseño y maquetación de páginas web sin tener que escribir todo el CSS desde cero. 

Analogía: Es como un kit de bloques de construcción LEGO: cada bloque (botones, menús, grids, etc.) ya está diseñado para encajar perfectamente con los demás, permitiéndote construir rápidamente una estructura sin tener que fabricar los ladrillos tú mismo.

1.2. Problemas que solucionan y ventajas clave:
- Los frameworks de CSS resuelven problemas comunes como:
- Inconsistencia visual entre diferentes partes de un sitio.
- Lentitud en el desarrollo, al tener que escribir estilos repetitivos.

Ventajas:
- Ahorro de tiempo: ya incluyen estilos y componentes listos para usar (botones, formularios, menús, etc.).
- Diseño consistente y responsivo: garantizan que la apariencia sea coherente y se adapte a diferentes tamaños de pantalla fácilmente.

---

### Pregunta 2: Bootstrap CSS - El Ecosistema Basado en Componentes

* **2.1.** Describe la filosofía principal de **Bootstrap**, centrada en **componentes pre-diseñados** (component-based).
* **2.2.** Investiga en la documentación de Bootstrap y crea una lista con **10 clases** fundamentales. Incluye el nombre de la clase y una breve definición de lo que hace. (Ej: `.container` - Centra y ajusta el ancho del contenido). Procura que la lista incluya clases de layout (grid), componentes y utilidades.
* **2.3.** Basado en tu investigación, menciona dos **ventajas** y dos **desventajas** claras de usar Bootstrap en un proyecto.

2.1. Filosofía principal: La filosofía de Bootstrap se centra en el enfoque “component-based” (basado en componentes), lo que significa que el framework proporciona piezas reutilizables de interfaz (botones, modales, barras de navegación, tarjetas, etc.) que se combinan como bloques de construcción para crear rápidamente interfaces limpias y coherentes.

2.2. 10 clases fundamentales de Bootstrap:

.container: Centra y limita el ancho del contenido.
.row: Crea una fila del sistema de grid (rejilla).
.col: Define columnas dentro de una fila.
.btn: Aplica estilo base de botón.
.btn-primary: Botón principal con color destacado.
.text-center: Centra el texto horizontalmente.
.d-flex: Aplica display: flex; a un elemento.
.justify-content-center: Centra elementos dentro de un contenedor flex.
.card	Crea un contenedor visual con sombra y borde.
.navbar	Aplica estilos a una barra de navegación superior.

2.3. Ventajas y desventajas de usar Bootstrap:
Ventajas:
- Desarrollo rápido gracias a los componentes listos.
- Diseño responsive sin esfuerzo.

Desventajas:
- Los sitios pueden verse “genéricos” si no se personaliza el estilo.
- Puede incluir más código del necesario, afectando el rendimiento.

---

### Pregunta 3: Tailwind CSS - El Enfoque "Utility-First"

* **3.1.** Describe la filosofía **"Utility-First"** (clases de utilidad) de **Tailwind CSS** y en qué se diferencia fundamentalmente del enfoque de Bootstrap.
* **3.2.** Investiga en la documentación de Tailwind y crea una lista con **10 clases** de utilidad. Incluye el nombre de la clase y el estilo CSS que aplica. (Ej: `.text-center` - Aplica `text-align: center;`). Procura que la lista incluya clases para manejo de colores, espaciado, tipografía y flexbox.
* **3.3.** Basado en tu investigación, menciona dos **ventajas** y dos **desventajas** claras de usar Tailwind CSS en un proyecto.

3.1. Filosofía “Utility-First”: Tailwind CSS se basa en el enfoque “Utility-First”, donde en lugar de usar componentes predefinidos, se utilizan clases pequeñas y específicas (como bg-blue-500 o p-4) para aplicar estilos directamente en el HTML.
A diferencia de Bootstrap, no se depende de estructuras fijas, sino que se construye el diseño desde cero con clases utilitarias.

3.2. 10 clases de utilidad de Tailwind CSS:

Clase
.text-center: text-align: center;
.bg-blue-500: background-color: #3B82F6;
.text-white: color: white;
.p-4: padding: 1rem;
.m-2: margin: 0.5rem;
.font-bold: font-weight: 700;
.flex: display: flex;
.justify-between: justify-content: space-between;
.items-center: align-items: center;
.rounded-lg: border-radius: 0.5rem;

3.3. Ventajas y desventajas de Tailwind CSS:

Ventajas:
- Alta personalización sin necesidad de sobrescribir estilos.
- Menor dependencia de clases genéricas o componentes prediseñados.

Desventajas:
- El HTML puede volverse extenso y difícil de leer por tantas clases.
- Requiere configuración inicial (build con PostCSS o CLI) para funcionar eficientemente.

---

### Pregunta 4: BEM - Organizando CSS Puro

* **4.1.** ¿Qué es la metodología **BEM** (Block, Element, Modifier)? Explica con tus propias palabras qué representa cada una de sus partes (Bloque, Elemento y Modificador).
* **4.2.** ¿Qué problema clave viene a solucionar BEM en el desarrollo con CSS puro? ¿Cómo ayuda a prevenir colisiones de estilos y a hacer el código más mantenible?
* **4.3.** Muestra un ejemplo de código HTML y CSS para un componente de "tarjeta de producto" (`product-card`) utilizando la sintaxis BEM. El bloque debe tener elementos como un título, una imagen y un botón, y el botón debe tener un modificador para un estado primario (ej. `product-card__button--primary`).

4.1. Qué es BEM y sus partes:
BEM (Block, Element, Modifier) es una metodología para escribir CSS modular, escalable y fácil de mantener.
Block (Bloque): el componente independiente (ej. product-card).
Element (Elemento): parte interna del bloque que cumple una función específica (ej. product-card__title).
Modifier (Modificador): una variación o estado del bloque o elemento (ej. product-card__button--primary).

4.2. Problema que soluciona:
BEM evita colisiones de estilos (cuando dos clases afectan el mismo elemento sin querer) y mejora la mantenibilidad del código, ya que cada componente tiene nombres únicos y predecibles.

4.3. Ejemplo HTML + CSS:

<div class="product-card">
  <img class="product-card__image" src="imagen.jpg" alt="Producto">
  <h2 class="product-card__title">Camiseta Deportiva</h2>
  <button class="product-card__button product-card__button--primary">Comprar</button>
</div>

.product-card {
  border: 1px solid #ddd;
  padding: 1rem;
  border-radius: 10px;
  text-align: center;
}

.product-card__image {
  width: 100%;
  border-radius: 10px;
}

.product-card__title {
  font-size: 1.2rem;
  margin: 0.5rem 0;
}

.product-card__button {
  padding: 0.5rem 1rem;
  border: none;
  cursor: pointer;
}

.product-card__button--primary {
  background-color: #007bff;
  color: white;
}

---

### Pregunta 5: Frameworks y CSS Puro - Conflictos y Convivencia

* **5.1.** ¿Es posible usar hojas de estilos personalizadas (CSS puro) junto a un framework? Explica las implicaciones y el orden en que deberían cargarse los archivos CSS en el HTML.
* **5.2.** Investiga sobre la **especificidad de CSS**. ¿Qué es y cómo puede generar conflictos al intentar sobreescribir un estilo de un framework? ¿Qué regla de estilo es más específica: la de una clase del framework (ej. `.btn-primary`) o una regla que tú escribas en tu CSS (ej. `#mi-boton-especial`)?
* **5.3.** ¿Es técnicamente posible y/o recomendable usar Bootstrap, Tailwind CSS y una hoja de estilos propia en un mismo proyecto? Argumenta sobre los posibles conflictos (ej. reseteo de estilos, colisión de nombres de clases) y problemas de rendimiento que esto podría causar.

5.1. Uso conjunto de CSS puro y frameworks:
Sí, es posible combinar CSS personalizado con un framework.
El orden correcto de carga debe ser:
- Framework CSS (Bootstrap, Tailwind, etc.)
- Tu hoja de estilos personalizada

Así, tus reglas pueden sobrescribir las del framework cuando sea necesario.

5.2. Especificidad y conflictos:

La especificidad en CSS determina qué regla tiene prioridad.
Por ejemplo:

Una regla con un ID (#) tiene más peso que una clase (.).

Entre .btn-primary (clase del framework) y #mi-boton-especial, gana la del ID, porque los selectores de ID son más específicos.

5.3. Usar Bootstrap, Tailwind y CSS propio a la vez:

Técnicamente es posible, pero no recomendable.

Conflictos:
- Reseteo de estilos entre frameworks.
- Colisión de nombres de clases (ambos usan .container, .btn, etc.).
- Aumento del peso del CSS, afectando el rendimiento.

Solo debería hacerse con una configuración muy controlada.

---

### Pregunta 6: Comparación y Veredicto Final

* **6.1.** Crea una comparativa simple que resuma las diferencias clave entre Bootstrap, Tailwind CSS y una metodología como BEM para CSS puro. Considera al menos los siguientes criterios: **Curva de Aprendizaje**, **Nivel de Personalización**, **"Limpieza" del HTML** y **Velocidad de prototipado**.
* **6.2.** ¿En qué tipo de proyecto recomendarías usar **Bootstrap**? ¿En cuál **Tailwind CSS**? ¿Y en cuál optarías por **CSS Puro + BEM**? Justifica tu respuesta basándote en las fortalezas y debilidades de cada enfoque.

**[ESPACIO PARA TU RESPUESTA 6]**