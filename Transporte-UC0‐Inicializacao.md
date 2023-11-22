# Caso de Uso 0: Inicialização

## Atribuição

- João Felipe (174140)

## Diagrama de Estado

<details>
<summary> Diagrama </summary>
![image](uploads/3170348553e4acbbb44225dbdad8e6c5/image.png)
</details>

## Design das Interfaces Gráficas

<details>
<summary> Interface </summary>
A base da interface gráfica inicial é mostrada a seguir. O exemplo mostra a visualização de um usuário não autenticado. Para cada cargo, diferentes opções estarão acessíveis nos headers.
![image](uploads/5bdbd38e702638386fa6288c6ed7a621/image.png)
</details>


## Pré-condições

Para a realização completa desse caso de uso, serão necessários usuários com permissões distintas, para a inicialização de diferentes interfaces.

- Banco de dados dos usuários
- Script para inserir um usuário no banco de dados
- Os componentes Vue que representam os headers de cada página
- *Opcional*: Caso de uso de "Gerenciamento de Usuários"

## Design do Banco de Dados