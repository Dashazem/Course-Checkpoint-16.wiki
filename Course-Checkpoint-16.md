## 1. ¿Por qué usamos Route Guards? responde que es, para que sirve, cuando las utilizaremos, riesgos de usarla y no usarla

**Route Guards** – son una técnica que permite proteger ciertas rutas en una aplicación web o restringir el acceso a determinadas vistas basadas en condiciones específicas, como puede ser la autenticación del usuario o sus permisos. Esto **sirve para** asegurarse que solo las personas adecuadas puedan acceder a contenido específico.

**Los Route Guards utilizamos para:**

- _Autenticación_: Verificar si el usuario está autenticado antes de permitir el acceso a una ruta. Si el usuario no está autenticado, puede ser redirigido a una página de inicio de sesión.
- _Autorización_: Comprobar si el usuario tiene los permisos necesarios para acceder a una ruta específica.
- _Redirección_: Redirigir a los usuarios a diferentes rutas basadas en su estado (por ejemplo, un usuario que intenta acceder a una ruta de administración podría ser redirigido a una página de acceso denegado si no tiene permisos).

**Riesgos de no usar Route Guards:**

   La ausencia de guardias de ruta puede llevar a una navegación descontrolada, donde Usuarios no autorizados pueden tener acceso a cualquier parte de la aplicación sin restricciones. Lo que puede producir:

- fugas de información confidencial; 
- uso de funcionalidades, creadas solo para área privada o administrativa;
- problemas de seguridad porque podrán manipular la aplicación de manera indebida; 
-puede llevar a errores y desorganización en el código, porque será más complicado manejar el estado de autenticación o permisos de usuario.

**Riesgos de usar Route Guards:**

   Implementar route guards puede aumentar la complejidad del código, especialmente si se utilizan múltiples niveles de protección y condiciones. Esto puede llevar a un mantenimiento más difícil y aumentar la posibilidad de errores.
- Si no se gestionan adecuadamente, pueden llevar a situaciones en las que los usuarios autorizados se ven bloqueados de funcionalidades necesarias. 
- Podrían añadir una carga adicional en el rendimiento de la aplicación, especialmente si se realizan verificaciones complicadas en cada cambio de ruta. Esto puede resultar en una ralentización de la navegación.
- Pueden dejar brechas de seguridad. Por ejemplo, si las verificaciones de autenticación son solo del lado del cliente, un usuario malintencionado podría manipular la aplicación y acceder a rutas restringidas.
- Puede generar una dependencia excesiva del estado de la aplicación. Si el estado no se gestiona correctamente (por ejemplo, si un usuario se desconecta pero aún tiene acceso a rutas protegidas), esto podría conducir a inconsistencias.

### Ejemplo de implementación Route Guards en React

```jsx

import React, { Component } from 'react';
import { BrowserRouter as Router, Switch, Route } from 'react-router-dom';

import Homepage from './homepage';
import Auth from './auth';
import PrivatePage from './private-page';



export default class App extends Component {
  constructor(props) {
    super(props);

    this.state = {
      loginStatus: "NOT_LOGGED_IN"
    };

    this.handleLoginSuccess= this.handleLoginSuccess.bind(this);
    this.handleLoginFailed = this.handleLoginFailed.bind(this);
  }

  handleLoginSuccess() {
    this.setState({
      loginStatus: "LOGGED_IN"
    });
  }

  handleLoginFailed() {
    this.setState({
      loginStatus: "NOT_LOGGED_IN"
    });
  }

  privatePages() {
    return [<PrivateRoute path="/private" component={PrivatePage} />];
  }

  render() {
    return (
      <div>
        <Router>
          <Switch>
            <Route path="/auth" render = {props => (
              <Auth {...props}  handleLoginSuccess = {this.handleLoginSuccess} handleLoginFailed = {this.handleLoginFailed} /> )}
            />

            <Route path="/" component={Homepage} />
            {this.state.loginStatus === "LOGGED_IN" ? (this.privatePages()) : null}
          </Switch>
        </Router>
      </div>
    );
  }
}
```

**En este ejemplo:**

Este código establece una configuración básica de rutas en una aplicación React con protección para las páginas privadas. Si un usuario intenta acceder a la ruta privada sin estar autenticado, no podrá hacerlo, ya que la ruta solo se renderiza si loginStatus es "LOGGED_IN".
  
1. El código importa `React` y `Component` desde la librería `react`; `BrowserRouter`, `Switch` y `Route` de `react-router-dom`, que son herramientas para implementar la navegación.

2. Se traen tres componentes personalizados: `Homepage`, `Auth` y `PrivatePage`, que representan diferentes pantallas de la aplicación.

3. En el constructor del componente App se inicializa el estado del componente, que contiene una propiedad llamada `loginStatus`, la cual por defecto es `"NOT_LOGGED_IN"`.

4. Se definen dos métodos, `handleLoginSuccess` y `handleLoginFailed`, para actualizar el estado de `loginStatus` según si el usuario se ha autenticado correctamente o no.

5. Método `privatePages` devuelve un arreglo que contiene un componente `PrivateRoute`, que es una ruta protegida. Esta ruta solo se agrega al renderizado si el usuario está autenticado.

6. En el método `render`, se utiliza `Router` para envolver las rutas. `Switch` permite que solo una ruta se muestre en un momento dado. Se configura de la siguiente manera:
     - La primera ruta es para el componente `Auth`, donde se pasan dos funciones para manejar el éxito y el fracaso del inicio de sesión.
     - La segunda ruta es para la `Homepage`, que se muestra a todos los usuarios.
     - Finalmente, si el `loginStatus` es `"LOGGED_IN"`, se invocan las páginas privadas (en este caso, la `PrivatePage`).


## 2. ¿Qué es una solicitud POST? responde que es, para que sirve, cuando las utilizaremos, riesgos de usarla y no usarla

Una **solicitud POST** es una petición que se utiliza para enviar datos a un servidor, donde esos datos pueden ser almacenados o utilizados de alguna manera.

**Sirve para:**
- _Registrar un nuevo usuario_: Cuando un usuario se registra en una aplicación, sus datos (como un nombre de usuario y una contraseña) se envían al servidor mediante una solicitud POST.
- _Enviar formularios_: Cuando un usuario completa un formulario y lo envía, esa información puede ser procesada por el servidor.
- _Actualizar información_: Las solicitudes POST también pueden ser utilizadas para actualizar datos existentes en el servidor.

**Utilizaremos solicitudes POST** cuando necesitemos enviar datos al servidor, por ejemplo:

- Al crear o actualizar recursos en una API.
- Al registrar usuarios, crear publicaciones, o cualquier otra acción que implique enviar información del cliente al servidor.

**Riesgos de no usar solicitudes POST**:
- _Limitaciones de funcionalidad_: No poder enviar datos al servidor significa que no podrás realizar ciertas acciones, como guardar información del usuario.
- _Confusión en la interacción_: La experiencia del usuario puede verse afectada si no pueden enviar información (por ejemplo, al no poder registrarse o enviar formularios).
  
**Riesgos de usar solicitudes POST**:

- _Seguridad_: Si no se protege adecuadamente, los datos enviados pueden ser interceptados. Siempre se debe utilizar HTTPS para proteger la información sensible.
- _Validación de datos_: Si no se valida adecuadamente la información antes de enviarla, se pueden generar errores en el servidor o incluso permitir la entrada de datos maliciosos.
- _Errores del servidor_: Si el servidor no maneja correctamente las solicitudes, puede llevar a problemas como fallos en la aplicación.

### Ejemplo de utilización de solicitud POST para la autenticación en el sitio web

```jsx
import React, { Component } from 'react';
import axios from 'axios';

export default class Login extends Component {
  constructor(props) {
    super(props);

    this.state = {
      email: "",
      password: "",
      errorText: ""
    }

    this.handleChange = this.handleChange.bind(this);
    this.handleSubmit = this.handleSubmit.bind(this);
  }

  handleChange(event) {
    this.setState({
      [event.target.name]: event.target.value,
      errorText: ""
    });
  }

  handleSubmit(event) {
    axios.post("https://api.devcamp.space/sessions",
      {
        client: {
          email: this.state.email,
          password: this.state.password
        }
      },
      { withCredentials: true}
    ).then(response => {
      if (response.data.status === "created") {
        this.props.handleSuccessfulAuth();
      } else {
        this.setState({
          errorText: "Wrong email or password"
        });
        this.props.handleUnsuccessfulAuth();
      }
      
    }).catch(error => {
      this.setState({
        errorText: "An error occured"
      });
      this.props.handleUnsuccessfulAuth();
    });

    event.preventDefault();
  }


  render() {
    return (
      <div>
        <h1>LOGIN TO ACCESS YOUR DASHBOARD</h1>

        <div>{this.state.errorText}</div>
        
        <form onSubmit={this.handleSubmit}>
          <input 
            type="email"
            name="email"
            placeholder="Your email"
            value={this.state.email}
            onChange={this.handleChange} 
          />

          <input 
            type="password"
            name="password"
            placeholder="Your password"
            value={this.state.password}
            onChange={this.handleChange} 
          />
        
          <div>
            <button type="submit">Login</button>
          </div>
        </form>
      </div>
    );
  }
}
```
**En este ejemplo:**
1.  El componente inicia estableciendo su estado inicial en el constructor, donde se definen tres propiedades: `email` - guarda el correo electrónico ingresado por el usuario; `password` -guarda la contraseña ingresada por el usuario; `errorText` - se utiliza para mostrar mensajes de error.

2.  El método `handleChange` se encarga de actualizar el estado del componente cuando el usuario escribe en los campos del formulario. Este método se asegura de limpiar el mensaje de error cada vez que el usuario realiza un cambio.

3. El método `handleSubmit` se ejecuta cuando el formulario es enviado. Este método realiza una solicitud POST utilizando **axios** (una biblioteca para hacer solicitudes HTTP). 
   - La solicitud se envía a la URL de la API correspondiente (en este caso `https://api.devcamp.space/sessions`) y contiene un objeto que incluye las credenciales del usuario (correo electrónico y contraseña) dentro de un objeto `client`.
   - Se añade la opción `{ withCredentials: true }` para permitir el envío de cookies junto con la solicitud.
   - Al recibir la respuesta del servidor, se verifica si la autenticación fue exitosa (es decir, si `response.data.status` es igual a `"created"`).
     - Si es exitosa, se ejecuta la función `handleSuccessfulAuth` que maneje la navegación del usuario a otra parte de la aplicación (dashboard).
     - Si no, se establece un mensaje de error que se mostrará al usuario, y se invoca `handleUnsuccessfulAuth` para manejar el estado de autenticación fallida.
   - En caso de que ocurra algún error durante la solicitud (por ejemplo, problemas de red), se captura el error y se muestra un mensaje genérico de error.

4. El método `render` representa la interfaz gráfica. Muestra un encabezado, mensaje de error si ocurre y un formulario con dos campos de entrada (para el correo y la contraseña) y un botón de envío. Cada campo de entrada está vinculado a los estados correspondientes y se actualiza utilizando el método `handleChange`.

## 3. ¿Cuáles son algunas cosas que puede hacer para prepararse para las entrevistas de trabajo?


Prepararse para una entrevista de trabajo como desarrollador se puede dividir en tres partes: preparación técnica, preparación de proyectos y preparación para preguntas de entrevista.

**Preparación Técnica** incluye:

   - Revisar los Fundamentos. Asegúrarse de tener un sólido conocimiento de HTML, CSS, JavaScript, Python, React.
   - Saber trabajar con Diagramas UML.
   - Conocer el manejo de bases de datos como MySQL y MongoDB.
   - Comprender conceptos de autenticación y autorización. Saber trabajar con API. Familiarízarse con RESTful APIs. 
   - Tener experiencia con herramientas de control de versiones, especialmente Git.
   - Conocer principios de diseño de UI/UX.

**Preparación de Proyectos** incluye:

   - Preparar un portafolio que muestre proyectos en los que hayas trabajado. Incluye descripciones, tecnologías utilizadas y tus contribuciones.
   - Si es posible, publicar proyectos en GitHub y asegúrarse de que el código esté bien documentado.

**Preparación para Preguntas de Entrevista** incluye:

   - Prepárarse para responder preguntas sobre tecnologías específicas, patrones de diseño, y problemas de código en tiempo real.
   - Reforzar las habilidades de comunicación y práctica respuestas para preguntas comunes como describir un desafío que enfrentaste y cómo lo superaste o como manejas el trabajo en equipo.
    - Investigar sobre la empresa: su historia, cultura, productos y competencia. Preparar preguntas para hacerle al entrevistador que muestren tu interés.
    - Practicar cómo explicar conceptos complejos de manera clara y concisa.
    - Mantenerse dispuesto a aprender nuevas tecnologías y enfoques, lo cual es crucial en el campo del desarrollo web.

