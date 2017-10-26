## Criando uma activity:
* Criar um layout xml na pasta res/layout;
* Criar código fonte Java dentro do diretório src/main/java;
* Declarar sua activity no AndroidManifest.xml em manifests;

## Ciclo de vida de uma activity
* https://dariomungoi.files.wordpress.com/2015/01/basic-lifecycle.png

## Intent
Basicamente, é definir uma intenção de iniciar outra atividade(activity), ou seja, trocar de tela.
Podemos colocar argumentos nessas intenções, como strings, boolean, objetos serializados e etc., para que a próxima activity receba esses argumentos para  poder processá-las. Veremos com mais detalhes no tópico **Serialização**.

## Adapter
* https://drive.google.com/open?id=0BxgGgf2nAVqOcWxvRXBXcUZ5NDA

## Serialização      
Quando dizemos que um objeto é serializado, estamos afirmando que este objeto será transformado em bytes, e poderá ser armazenado em disco ou transmitido por um stream.       
No nosso caso, iremos utilizar a serialização de objetos para passar um pokemon selecionado para a activity de detalhes.    
       
*Extra*: **Parcelable:** Mesma ideia do serializable, porem mais performático e difícil de implementar. **Detalhe:** Existe um plugin no Android Studio que facilita a implementação.       
[About Parcelable](https://developer.android.com/reference/android/os/Parcelable.html)



