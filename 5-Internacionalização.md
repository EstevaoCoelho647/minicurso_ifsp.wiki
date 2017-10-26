## Internacionalização do app

Internacionalização do app é a adição de arquivos/recursos no projeto que serão carregados de acordo com a configuração de idioma de um device. No nosso caso, teremos dois arquivos strings.xml (mesmo nome), porém um com textos no idioma inglês e outro no idioma português. Quando o seu app for carregado, ele saberá qual strings.xml utilizar de acordo com a configuração de idioma existente no device.

## Execução
* O projeto já é criado com um arquivo strings.xml no package res/value. Portanto, nesse arquivo deixe apenas suas strings do idioma inglês.

* Clique com o botão direito no package res/value e selecione _new_ -> _values resource file_.     

* Na nova janela aberta, escreva no campo _File Name:_ *strings*. No _Available qualifiers_, selecione: Locale - pt:Portuguese , BR:Brazil e clique em OK.

* Pronto, você já tem um novo arquivo onde suas strings no idioma português estarão.

* *LEMBRE-SE* Os mesmos recursos devem estar nos dois ou demais arquivos strings.xml, sendo assim, a única diferença será o idioma dos textos. Caso contrário, dará erro na compilação do projeto.


