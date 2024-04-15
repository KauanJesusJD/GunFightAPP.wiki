&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Como se sabe, o aplicativo mobile vai ser feito na linguagem Dart, e nessa linguagem tem os chamados **Widgets**, que e o recurso principal do Dart. Nessa Wiki vamos explicar a fundo como cada Widget vai ser utilizado nesse aplicativo  e mostrar de forma geral como vai funcionar sua implementação dentro do guia de Gun Fight.
> 📓 Para saber mais onde cada Widget e utilizado,[ visite essa Wiki](https://github.com/KauanJesusJD/GunFightAPP/wiki/Widgets-utilizado). Toda a explicação está usando de base a própria documentação oficial do Flutter, que pode ser acessada [aqui](https://api.flutter.dev/index.html)

***

# Text Class
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Esse Widget mostra um texto do tipo string de uma fonte só, que pode ser dividido em varias linhas dentro do aplicativo ou so estourar as bordas dependendo da configuração dos códigos. Ele aceita diversos parâmetros, e pode ser construido e usado de diferentes formas, mas dentro de nosso aplicativo a construção será o seguinte:
`Text (String data, {Key? key, TextStyle? style, TextAlign? textAlign, TextOverflow? overflow, int? maxLines, Color? selectionColor})?`<br>
* Data ▶️ String: O texto que vai ser mostrado, entre aspas.
* maxLines ▶️ int:Uma forma opcional de definir um número máximo de linhas para o texto abranger, quebrando-o se for necessario. Se ele passar do limite ele vai "estourar" de forma definida pelo **Overflow**.
* Overflow ▶️ TextOverflow: Forma que o texto vai estourar.
* selectionColor ▶️ color: Cor quando seleciona um texto.
* style ▶️ TextStyle: O estilo de fonte utilizado, se estiver nulo vai utilizar a padrão mais próxima.
* textAlign ▶️ TextAlign: Forma que o texto vai se alinhar horizontalmente.<br>
**Outro exemplo usado de forma adversa a esse aplicativo:**<br>
`Container(
     width: 100,
     decoration: BoxDecoration(border: Border.all()),
     child: Text(overflow: TextOverflow.ellipsis, 'Hello $_name, how are you?'))`<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;No geral, ele será usado de forma bem básica aqui. Colocaremos os textos separados por seu respectivo bloco e colocaremos o seu alinhamento como "centro". A sua quantidade máxima de linhas e o overflow sera utilizados para fazer o texto se esvair ao fim de cada bloco de texto, dando uma aparência diferente, inclusiva o color será definido como amarelo e não terá como selecionar o texto. A fonte utilizada será uma que simule um dialogo de videogame antigo.<br>
**Mais exemplos de sua utilização:**<br>

`Text(
  overflow: TextOverflow.fade,
  maxLines: 1,
  'Hello $_name, how are you?')`

// ...

`Text(
  overflow: TextOverflow.fade,
  softWrap: false,
  'Hello $_name, how are you?')`

# FloatingActionButton class 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Um material para um botão flutuante que executa alguma ação atrelado a seu código de algum jeito. Se mais de um botão for usado dentro de uma **rota**, tem que fazer cada um ter uma única heroTag, se não uma exceção vai ser ativada. O FloatingActionButton normalmente fica dentro de um Scaffold. Exemplo de construção dele abaixo:<br>
`FloatingActionButton({Key? key, Widget? child, String? tooltip, Color? foregroundColor, Color? backgroundColor, Color? focusColor, Color? hoverColor, Color? splashColor, Object? heroTag = const _DefaultHeroTag(),VoidCallback? onPressed, MouseCursor? mouseCursor, bool mini = false, ShapeBorder? shape})`<br>
* backgroundColor → Color?: Cor de fundo do botão.
* child → Widget?:O widget embaixo do desse Widget dentro da arvore de códigos do "child".
* hoverColor → Color?:A cor usada para preencher o botão quando o mouse está por cima dele.
* heroTag → Object?:A tag adicionado ao botão utilizando do Hero Widget.
* splashColor → Color?:O splash de cor que vai ocorrer quando o botão for pressionado.
* mouseCursor → MouseCursor?:O cursor do mouse quando você clica no botão ou está sobrevoando por cima dele.
* onPressed  → VoidCallback?:A ação ativada quando o botão e pressionado ou ativado.
* shape → ShapeBorder?: O formato do material do botão.
* foregroundColor → Color?:A cor padrão de ícones e textos junto com o botão.
* focusColor → Color?:A cor utilizada para preencher o botão quando ele tem um foco de entrada.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Aqui o botão também será usada de forma simples, sendo usado somente para a navegação entre as paginas do aplicativo (Menu, Design e Emppresa). Sempre haverá dois deles em cada tela, com uma tag hero diferente cada um e sempre mudando o local onde ele vai enviar o usuário dependendo da pagina que ele estiver, sendo esse o gatilho quando ele for pressionado. Sua cor de fundo será preto e a borda amarela, com o formato retangular. Quando ele for pressionado ou estiver sendo pressionado ira ser preenchido com a cor laranja.
