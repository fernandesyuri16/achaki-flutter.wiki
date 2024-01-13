**Introdução**
Este documento descreve a arquitetura MVC (Model-View-Controller) adotada para o desenvolvimento do projeto AchaKi. A arquitetura MVC é escolhida para proporcionar uma organização clara do código, facilitando a manutenção e a compreensão do sistema.
* Este projeto utiliza:
> Flutter para a camada de visualização (View); </br>
> PHP para a camada de controle back-end (Controller) e modelo (Model).

**Visão Geral da Arquitetura**
O AchaKi segue a arquitetura MVC para separação eficiente de responsabilidades. A camada Model gerencia os dados e a lógica de negócios, a View lida com a interface do usuário no Flutter, e o Controller coordena a lógica e responde às interações do usuário em PHP.

Model:
A camada Model é responsável pelo gerenciamento de dados e lógica de negócios.

View:
A camada View cuida da interface do usuário usando o framework Flutter.

EXEMPLO:

`// login_page.dart`
`import 'package:flutter/material.dart';`

`class LoginPage extends StatelessWidget {`
  `final TextEditingController _usernameController = TextEditingController();`
  `final TextEditingController _passwordController = TextEditingController();`

  `@override`
  `Widget build(BuildContext context) {`
    `return Scaffold(`
      `appBar: AppBar(`
        `title: Text('Login'),`
      `),`
      `body: Padding(`
        `padding: const EdgeInsets.all(16.0),`
        `child: Column(`
          `mainAxisAlignment: MainAxisAlignment.center,`
          `children: [`
            `TextField(`
              `controller: _usernameController,`
              `decoration: InputDecoration(labelText: 'Username'),`
            `),`
            `SizedBox(height: 10),`
            `TextField(`
              `controller: _passwordController,`
              `obscureText: true,`
              `decoration: InputDecoration(labelText: 'Password'),`
            `),`
            `SizedBox(height: 20),`
            `ElevatedButton(`
              `onPressed: () {`
                `_handleLoginButtonPressed();`
              `},`
              `child: Text('Login'),`
            `),`
          `],`
        `),`
      `),`
    `);`
  `}`

  `void _handleLoginButtonPressed() {`
    `// Lógica para chamar o método de login no AuthController`
    `String username = _usernameController.text;`
    `String password = _passwordController.text;`

    `authController.login(username, password);`
  `}`
`}`


`UserModel`
`A classe UserModel representa a entidade de usuário, incluindo métodos para interagir com o backend PHP, como autenticação e recuperação de dados do usuário.`

EXEMPLO:
`// user_model.dart`
`class UserModel {`
  `String username;`
  `String email;`

  `UserModel({required this.username, required this.email});`

  `Future<bool> authenticate(String password) async {`
    `await Future.delayed(Duration(seconds: 1));`
    `return true;`
  `}`
`}`

Controller (Controlador)
A camada Controller gerencia a lógica de coordenação e responde às interações do usuário.

AuthController
O AuthController lida com a autenticação do usuário, comunica-se com UserModel para validar credenciais e atualiza a interface do usuário conforme necessário.

class AuthController {
  // Lógica de autenticação e interação com UserModel
}

Comunicação entre Componentes
A comunicação ocorre principalmente por meio de solicitações HTTP.

O Flutter faz solicitações HTTP para endpoints PHP no backend.
O PHP processa as solicitações, interage com o banco de dados e retorna dados ao Flutter.
Estrutura do Projeto
A estrutura do projeto segue as convenções do Flutter para organização de diretórios.

bash
Copy code
/lib
  /models
    user_model.dart
  /views
    login_page.dart
  /controllers
    auth_controller.dart
Interfaces
As interfaces entre os componentes são definidas pelos métodos e propriedades das classes. As interfaces HTTP são documentadas nos endpoints do backend.

Segurança
Medidas de segurança incluem a validação de entrada no lado do servidor e a proteção contra ataques comuns, como injeção de SQL.

