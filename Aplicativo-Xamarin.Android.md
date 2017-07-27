Conforme apresentado no tópico [[Aplicativo ou Organização|Aplicativo ou Organização]], a criação de uma aplicação é bem simples.

Para criar uma aplicação** Xamarin.Android** alguns passos são necessários:
1. Adicionar um novo aplicativo - Na opção _OS_, selecionar **Android** e em _Platform_, selecionar **Xamarin**;
1. Criar um keystore para assinatura do aplicativo;
1. Vincular o repositório do seu projeto localizado em seu controle de versão preferido(Visual Studio Team Services, Github ou Bitbucket) ao mobile center;
1. Definir a estrutura o build automatizado; e
1. Definir sua lista de distribuição.

Estes passos serão descritos nos tópicos abaixo.

## Criando uma Keystore
A criação da Keystore é necessária para que o aplicativo possa ser assinado. Temos duas formas de criação: 
* Linha de comando
* Visual Studio 

### Linha de comando
Para criar a keystore via linha de comando, devemos utilizar uma ferramenta de linha de comando, instalada junto com o JDK do java, denominada **keytool**.

Esta ferramenta está localizada, basicamente, em _C:\Program Files\Java\jdk<java_version>\bin_.
O comando básico para criação da keystore pode ser conferido abaixo:

`keytool -genkeypair -v -keystore <filename.keystore> -alias <key-name> -keyalg RSA -keysize 2048 -validity 10000`

Algumas informações serão solicitadas após a execução deste comando. Guarde-as bem, como o **password**. Você irá precisar sempre que desejar assinar seus aplicativos.

Para maiores detalhes sobre o keytool, clique [aqui](http://docs.oracle.com/javase/6/docs/technotes/tools/windows/keytool.html).

### Visual Studio
É possível gerar a keystore através do Visual Studio. É uma tarefa bem simples.
Defina a configuração do seu projeto para **Release**.
Em seu projeto Android, clique com o botão direito do mouse e escolha a opção **Archive**.

![](https://github.com/codefc/RandomHacksMobileCenter/blob/master/screenshots/vs_achive.png)

Aguarde a compilação do seu projeto, selecione a versão que foi compilada e em seguida clique no botão **Distribute**.

![](https://github.com/codefc/RandomHacksMobileCenter/blob/master/screenshots/vs_distribute_button.png)

Na janela _Distribute_, clique no botão **AD HOC**. Serão exibidos todos os keystores que você possui. Clique no botão **+** para adicionar uma nova keystore.

Agora basta preencher os campos conforme solicitado. 

![](https://github.com/codefc/RandomHacksMobileCenter/blob/master/screenshots/vs_android_keystore.png)

Os campos mais importantes são:
* Alias
* Password
* Confirm
* Full Name

Guarde bem as informações. Após preenchidos os campos, clique em **Create**. Pronto! Sey keystore foi criado. 
Após a criação, na listagem de keystore, clique duas vezes sobre o novo keystore e obtenha o path de sua localização.