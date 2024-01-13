# Arquitetura MVC para o Projeto AchaKi

## Introdução
Este documento descreve a arquitetura MVC (Model-View-Controller) adotada para o desenvolvimento do projeto [Nome do Projeto]. A arquitetura MVC é escolhida para proporcionar uma organização clara do código, facilitando a manutenção e a compreensão do sistema. 

Este projeto utiliza:

> Flutter para a camada de visualização (View);

> PHP para a camada de controle (Controller) e modelo (Model).

## Visão Geral da Arquitetura
O AchaKi segue a arquitetura MVC para separação eficiente de responsabilidades. A camada Model gerencia os dados e a lógica de negócios, a View lida com a interface do usuário no Flutter, e o Controller coordena a lógica e responde às interações do usuário.

## Model (Modelo)
A camada Model é responsável pelo gerenciamento de dados e lógica de negócios.

### UserModel
```
// user_model.dart
class UserModel {
  String username;
  String email;

  UserModel({required this.username, required this.email});

  Future<bool> authenticate(String password) async {
    await Future.delayed(Duration(seconds: 1));
    return true;
  }
}
```

View
A camada View cuida da interface do usuário usando o framework Flutter.

EXEMPLO:

LoginPage
```
// login_page.dart
import 'package:flutter/material.dart';

class LoginPage extends StatelessWidget {
  final TextEditingController _usernameController = TextEditingController();
  final TextEditingController _passwordController = TextEditingController();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Login'),
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            TextField(
              controller: _usernameController,
              decoration: InputDecoration(labelText: 'Username'),
            ),
            SizedBox(height: 10),
            TextField(
              controller: _passwordController,
              obscureText: true,
              decoration: InputDecoration(labelText: 'Password'),
            ),
            SizedBox(height: 20),
            ElevatedButton(
              onPressed: () {
                _handleLoginButtonPressed();
              },
              child: Text('Login'),
            ),
          ],
        ),
      ),
    );
  }

  void _handleLoginButtonPressed() {
    String username = _usernameController.text;
    String password = _passwordController.text;
    authController.login(username, password);
  }
}
```

Controller (Controlador)
A camada Controller gerencia a lógica de coordenação e responde às interações do usuário.

EXEMPLO:
```
AuthController
// auth_controller.dart
import 'user_model.dart';

class AuthController {
  final UserModel _userModel;

  AuthController(this._userModel);

  Future<bool> login(String username, String password) async {
    await Future.delayed(Duration(seconds: 1));
    bool isAuthenticated = await _userModel.authenticate(password);

    if (isAuthenticated) {
      // Realize ações necessárias após a autenticação bem-sucedida
    }

    return isAuthenticated;
  }
}
```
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