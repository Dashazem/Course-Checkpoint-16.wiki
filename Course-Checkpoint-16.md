## ¿Por qué usamos Route Guards? responde que es, para que sirve, cuando las utilizaremos, riesgos de usarla y no usarla

**Route Guards** – son una técnica que permite proteger ciertas rutas en una aplicación web o restringir el acceso a determinadas vistas basadas en condiciones específicas, como puede ser la autenticación del usuario o sus permisos. Esto sirve para asegurarse que solo las personas adecuadas puedan acceder a contenido específico.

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

### En este ejemplo:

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
