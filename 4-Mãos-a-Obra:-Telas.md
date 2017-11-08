## Estrutura
Basicamente, no nosso aplicativo utilizaremos 3 telas.
Cada tela será uma nova **Activity**. Portanto na nossa aplicação teremos 2 Activities e 1 Dialog.

### Activity Main
Será a nossa primeira tela, onde será mostrado a lista de notas do usuário com um botão para adicionar uma nova nota.

### Activity Note
Será nossa segunda tela, o usuário por meio do botão da Activity main acessará essa tela que vai conter duas labels: Titulo e Corpo da nota. Nessa tela teremos um outro botão para o usuário escolher a cor da sua nota. Para isso utilizaremos uma Dialog com um color picker.

### Dialog
Essa dialog deverá conter cores para o usuário escolher. Assim que o usuário escolhe uma cor, a mesma se torna automaticamente a cor da nota que está sendo criada.
Para uma melhor didática utilizaremos uma lib de terceiro. Veremos nas próximas aulas.