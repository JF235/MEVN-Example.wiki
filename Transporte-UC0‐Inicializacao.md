# Caso de Uso 0: Inicialização

## Atribuição

- João Felipe (174140)

## Diagrama de Estado

<details>
<summary> Diagrama </summary>
![image-1](https://github.com/JF235/MEVN-Example/assets/60894946/a4d9c199-2780-4f5f-a699-f0832e1ce8ea)
</details>

## Design das Interfaces Gráficas

<details>
<summary> Interface </summary>
A base da interface gráfica inicial é mostrada a seguir. O exemplo mostra a visualização de um usuário não autenticado. Para cada cargo, diferentes opções estarão acessíveis nos headers.
![image](https://github.com/JF235/MEVN-Example/assets/60894946/8c2016d8-9bbb-4370-b8f3-753c9f6b8b36)
</details>


## Pré-condições

Para a realização completa desse caso de uso, serão necessários usuários com permissões distintas, para a inicialização de diferentes interfaces.

- Banco de dados dos usuários
- Script para inserir um usuário no banco de dados
- Os componentes Vue que representam os headers de cada página
- *Opcional*: Caso de uso de "Gerenciamento de Usuários"

## Design do Banco de Dados