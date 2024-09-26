# Course Checkpoint 18

## 1. ¿Qué es un Modal?


Un modal es una ventana emergente o cuadro de diálogo que aparece sobre el contenido principal de una página web, usualmente para captar la atención del usuario y mostrarle información importante o interactuar con él sin abandonar la página actual. Los modales suelen ser superpuestos sobre el resto del contenido y generalmente impiden la interacción con el resto de la página mientras están abiertos (se conoce como **comportamiento bloqueante**).

### Beneficios del uso de Modales:

1. Interactividad sin redirección: Permite mostrar información importante sin que el usuario tenga que abandonar la página actual.
   
2. Buena experiencia de usuario (UX): Se utiliza para confirmar acciones importantes (eliminaciones, pagos, etc.) o proporcionar información adicional sin interrumpir el flujo del usuario.
   
3. Mejora de la conversión: En el caso de e-commerce, se usan para mostrar promociones o formularios rápidos, lo que mejora la tasa de conversión.

### Casos de uso de Modales:

- Confirmación de acciones: Antes de realizar una acción crítica como eliminar una cuenta, se muestra un modal de confirmación.

- Inicios de sesión y formularios: Iniciar sesión en una ventana modal en lugar de redirigir a una nueva página.
  
- Promociones o anuncios: Mostrar cupones o descuentos en tiendas online.


#### Ejemplo de un modal en HTML/CSS/JS:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Modal Example</title>
  <style>
    /* Estilos del modal */
    .modal {
      display: none;
      position: fixed;
      z-index: 1;
      left: 0;
      top: 0;
      width: 100%;
      height: 100%;
      background-color: rgba(0,0,0,0.5); /* Fondo oscuro */
    }

    .modal-content {
      background-color: white;
      margin: 15% auto;
      padding: 20px;
      width: 30%;
    }

    .close-btn {
      color: red;
      float: right;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <h2>Haz clic en el botón para abrir el modal</h2>
  <button id="openModal">Abrir Modal</button>

  <div id="myModal" class="modal">
    <div class="modal-content">
      <span class="close-btn" id="closeModal">&times;</span>
      <p>Este es el contenido del modal</p>
    </div>
  </div>

  <script>
    const modal = document.getElementById("myModal");
    const openBtn = document.getElementById("openModal");
    const closeBtn = document.getElementById("closeModal");

    openBtn.onclick = () => modal.style.display = "block";
    closeBtn.onclick = () => modal.style.display = "none";
    window.onclick = (e) => {
      if (e.target === modal) {
        modal.style.display = "none";
      }
    }
  </script>
</body>
</html>
```
El resultado se puede apreciar en la siguiente imagen:

![image](https://github.com/user-attachments/assets/a581a4f6-39a4-43c8-927a-5c32640059eb)


### Problemas o desventajas de los Modales:

- UX intrusivo: Los modales mal implementados pueden ser molestos, especialmente si no están claramente conectados a una acción o se abren de forma inesperada.

- Accesibilidad: Sin la debida atención a la accesibilidad (uso de `aria-labels`, navegación con teclado, etc.), los modales pueden ser difíciles de usar para personas con discapacidades. Para evita esto, en el caso de `aria-labels`, podría ser de la siguiente manera:

```js
<button aria-label="Cerrar" onClick={handleClose}>X</button>
```
  > Si un botón o un icono no tiene una etiqueta de texto visible, el `aria-label` puede proporcionar esa información. Por ejemplo, un botón de cerrar con una “X” puede tener aria-label="Cerrar" (como en el código de arriba) para que los lectores de pantalla puedan anunciar su función.

- Desempeño: Si los modales están sobrecargados de contenido o son innecesariamente complejos, pueden afectar el rendimiento de la página.
  
### Modal en React

En **React**, los modales se implementan como componentes que pueden mostrar contenido sobre la página actual. Al ser una librería basada en componentes, React permite encapsular la lógica y el diseño del modal en un único componente reutilizable. Los modales en React siguen los mismos principios básicos de HTML/JS, pero se integran con el ciclo de vida de los componentes y el estado.

En esa línea, algunos aspectos importantes a destacar del uso de modales en React son:

- Componentización: Los modales pueden encapsularse como componentes reutilizables, lo que mejora la mantenibilidad del código.
  
- Control mediante estado: En React, los modales se muestran u ocultan a través del estado, lo que permite un control preciso del momento en que se renderizan.

- Composición: El contenido del modal puede variar y ser flexible, ya que React permite pasar JSX como `children`.

En ese sentido, dicha flexibilidad de React nos permite usar modales en el lugar que queramos, asi incluso podemos implementar la vista previa de imágenes o videos, en la cual un modal puede mostrar contenido multimedia sin que el usuario abandone la página actual.

Por otra lado, tambien cabe mencionar que se puede usar la libreria `react-modal`, la cual simplifica la creación de modales en aplicaciones React. Ofrece un modal accesible y completamente controlado, además de ser fácil de configurar y personalizar. La ventaja de usar esta librería en lugar de crear modales desde cero es que maneja muchas de las mejores prácticas de accesibilidad (como el manejo del foco) y proporciona una interfaz sencilla para trabajar con modales.

En ese contexto, en general implementar un modal básico es sencillo, solo se necesita definir el estado para controlar su visibilidad. Tal y como se puede apreciar a continuación:

```jsx
import React, { useState } from 'react';
import Modal from 'react-modal';

// Establecer el elemento raíz para la accesibilidad
Modal.setAppElement('#root');

function App() {
  const [modalIsOpen, setModalIsOpen] = useState(false);

  const openModal = () => setModalIsOpen(true);
  const closeModal = () => setModalIsOpen(false);

  return (
    <div>
      <button onClick={openModal}>Abrir Modal</button>
      <Modal
        isOpen={modalIsOpen}
        onRequestClose={closeModal}
        contentLabel="Ejemplo de Modal"
        style={{
          overlay: {
            backgroundColor: 'rgba(0, 0, 0, 0.75)',
          },
          content: {
            color: 'lightsteelblue',
            top: '50%',
            left: '50%',
            right: 'auto',
            bottom: 'auto',
            marginRight: '-50%',
            transform: 'translate(-50%, -50%)',
          },
        }}
      >
        <h2>Contenido del Modal</h2>
        <p>Aqui vendria el contenido que queremos</p>
        <button onClick={closeModal}>Cerrar Modal</button>
      </Modal>
    </div>
  );
}

export default App;
```
Tambien cabe señalar que aunque es una libreria flexible y liviana, algunos desarrolladores pueden sentir que la personalización completa de los estilos requiere más trabajo que con un modal implementado desde cero.


## 2. ¿Qué es el Scroll Infinito?

El scroll infinito es una técnica en la que el contenido de una página web se carga de manera continua a medida que el usuario se desplaza hacia abajo. En lugar de tener que hacer click en un botón para cargar más contenido (como "Siguiente" o "Cargar más"), los nuevos elementos de contenido se cargan automáticamente sin la necesidad de interacción adicional.


### Beneficios del uso de Scroll Infinito:

1. Mejora la experiencia del usuario: El usuario puede consumir grandes cantidades de contenido sin interrupciones. Esto es ideal para sitios que dependen de la exploración continua, como redes sociales o sitios de imágenes.
   
2. Incrementa la retención del usuario: Al no requerir interacciones adicionales como hacer click en un botón de "Cargar más", el usuario puede seguir navegando sin fricción, lo que aumenta el tiempo en el sitio.

3. Carga progresiva: Los datos se cargan en lotes pequeños, lo que mejora la carga inicial de la página, y el contenido se va añadiendo conforme es necesario.

### Casos de uso de Scroll Infinito:

- Redes sociales: Plataformas como Facebook o Instagram utilizan scroll infinito para cargar publicaciones continuamente a medida que el usuario se desplaza.

- Tienda online: Algunas tiendas de comercio electrónico cargan más productos a medida que el usuario sigue explorando la página de resultados.

- Blogs y sitios de noticias: Al leer un artículo, pueden aparecer más artículos sugeridos a medida que se sigue desplazando hacia abajo.

Como podemos ver, existen diversos usos o situaciones en los que esta funcionalidad puede implementarse, no obstante, hay que diferenciarla de la paginación y "cargar más" que también pueden usarse de forma alternativa para mostrar más contenido, visualmente podemos apreciar las diferencias en la siguiente imagen:

![Infinite Scroll](https://miro.medium.com/v2/resize:fit:720/format:webp/0*QDMYnsynIAp6Hojg.jpg)

A continuación, un ejemplo que detalla el código usado para crear el scroll infinito en html/css/javascript:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Scroll Infinito</title>
  <style>
    body {
      font-family: Arial, sans-serif;
    }
    .item {
      margin: 20px;
      padding: 20px;
      background-color: #f1f1f1;
      border: 1px solid #ddd;
    }
  </style>
</head>
<body>

  <div id="content">
    <!-- Contenido inicial -->
  </div>

  <script>
    let page = 1;

    const loadMoreContent = () => {
      for (let i = 1; i <= 5; i++) {
        const newItem = document.createElement("div");
        newItem.className = "item";
        newItem.innerHTML = `Elemento cargado: Página ${page}, Elemento ${i}`;
        document.getElementById("content").appendChild(newItem);
      }
      page++;
    };

    // Cargar el contenido inicial
    loadMoreContent();

    window.onscroll = () => {
      if (window.innerHeight + window.scrollY >= document.body.offsetHeight) {
        loadMoreContent();
      }
    };
  </script>
</body>
</html>
```

### Desventajas del Scroll Infinito:

- Dificultad de navegación: Para usuarios que desean llegar a un punto específico en una página (por ejemplo, al pie de la página), el scroll infinito puede ser frustrante, ya que no tienen un punto de referencia claro.

- Problemas de rendimiento: Si se cargan demasiados datos en una sola sesión, esto puede afectar negativamente el rendimiento de la página, especialmente en dispositivos móviles.

- Accesibilidad: Usuarios con dispositivos o conexiones lentas pueden tener problemas para manejar la carga constante de contenido. Además, para usuarios que navegan con teclado o lectores de pantalla, el scroll infinito puede complicar la navegación.

- SEO: Los sitios con scroll infinito pueden ser difíciles de indexar correctamente por los motores de búsqueda si no se implementa adecuadamente. Si no se gestionan bien los cambios en la URL o las secciones, es posible que los motores de búsqueda no vean el contenido completo.

### Scroll Infinito en React

En React, el scroll infinito suele implementarse con una combinación de eventos del DOM y estados, a menudo utilizando APIs para cargar más contenido dinámicamente a medida que el usuario se desplaza. Se puede implementar usando el evento `scroll`, o utilizando librerías como `react-infinite-scroll-component`.

En la implementación de scroll infinito en React, las propiedades `innerHeight`, `scrollTop`, y `offsetHeight` son clave para detectar cuándo el usuario ha llegado al final de una página o un contenedor para cargar más contenido automáticamente. Estas propiedades nos permiten medir la posición actual del usuario en la ventana o contenedor de scroll y verificar si es necesario cargar más datos.

#### Explicación de las Propiedades:

1. `window.innerHeight`:

- Esta propiedad devuelve la altura del área de contenido visible del navegador (viewport), es decir, la altura de la ventana.

- Ejemplo: Si window.innerHeight es 800px, significa que 800 píxeles verticales de la página son visibles en ese momento.

2. `document.documentElement.scrollTop` o `window.scrollY`:

- Esta propiedad mide la cantidad de píxeles que el contenido ha sido desplazado desde la parte superior de la página. En otras palabras, indica cuán lejos ha hecho scroll el usuario.

- Ejemplo: Si el valor de scrollTop es 1000px, significa que el usuario ha desplazado la página 1000 píxeles hacia abajo desde la parte superior.

3. `document.documentElement.offsetHeight`:

- Esta propiedad devuelve la altura total del documento, incluyendo las partes no visibles (las que están fuera del viewport).

- Ejemplo: Si offsetHeight es 5000px, significa que el contenido de la página completa es de 5000 píxeles de alto.

En definitiva, estas tres propiedades se combinan para detectar si el usuario ha llegado al final de la página o del contenedor. La fórmula para determinar si uno esta al final del scroll es:

```js
if (window.innerHeight + document.documentElement.scrollTop >= document.documentElement.offsetHeight) {
  // El usuario ha llegado al final de la página
}
```
La fórmula funciona de la siguiente manera:

- `window.innerHeight`: Es la cantidad de contenido visible actualmente.

- `document.documentElement.scrollTop`: Es el número de píxeles que el usuario ha desplazado desde la parte superior de la página.

- `document.documentElement.offsetHeight`: Es la altura total de la página, es decir, todo el contenido, incluyendo lo que no es visible.

Cuando `innerHeight` + `scrollTop` es mayor o igual que `offsetHeight`, significa que el usuario ha hecho scroll hasta el final de la página, y es el momento de cargar más contenido.

A continuación, podemos ver un ejemplo básico de cómo implementar scroll infinito en React utilizando estas propiedades:

```jsx
import React, { useState, useEffect } from 'react';

const InfiniteScroll = () => {
  const [items, setItems] = useState(Array.from({ length: 20 }));
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    // Agregar el evento de scroll
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  const handleScroll = () => {
    if (window.innerHeight + document.documentElement.scrollTop >= document.documentElement.offsetHeight - 5) {
      // Si el usuario llega al final de la página, cargamos más elementos
      loadMoreItems();
    }
  };

  const loadMoreItems = () => {
    if (loading) return;

    setLoading(true);

    setTimeout(() => {
      setItems(prev => [...prev, ...Array.from({ length: 20 })]);
      setLoading(false);
    }, 1000); // Simulamos un retardo de carga de 1 segundo
  };

  return (
    <div>
      <ul>
        {items.map((_, index) => (
          <li key={index}>Elemento #{index + 1}</li>
        ))}
      </ul>
      {loading && <p>Cargando más elementos...</p>}
    </div>
  );
};

export default InfiniteScroll;
```
En definitiva, podemos ver que esta funcionalidad facilita la navegación fluida y permite consumir contenido sin interrupciones, lo que es ideal para plataformas como redes sociales, catálogos de productos y noticias. En contraste, en grandes listas, el usuario puede tener problemas para volver a un contenido específico porque no hay puntos de referencia claros (como paginación). Asi mismo, si no se gestiona correctamente, el scroll infinito puede sobrecargar el navegador, ya que sigue añadiendo elementos sin liberar memoria.

