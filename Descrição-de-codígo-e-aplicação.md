&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Como se sabe, o aplicativo mobile vai ser feito na linguagem Dart, e nessa linguagem tem os chamados **Widgets**, que e o recurso principal do Dart. Nessa Wiki vamos explicar a fundo como cada Widget vai ser utilizado nesse aplicativo  e mostrar de forma geral como vai funcionar sua implementação dentro do guia de Gun Fight.
> 📓 Para saber mais onde cada Widget e utilizado,[ visite essa Wiki](https://github.com/KauanJesusJD/GunFightAPP/wiki/Widgets-utilizado). Toda a explicação está usando de base a própria documentação oficial do Flutter, que pode ser acessada [aqui](https://api.flutter.dev/index.html)

***

# Text Class
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Esse Widget mostra um texto do tipo string de uma fonte só, que pode ser dividido em varias linhas dentro do aplicativo ou so estourar as bordas dependendo da configuração dos códigos. Ele aceita diversos parâmetros, e pode ser construido e usado de diferentes formas, mas dentro de nosso aplicativo a construção será o seguinte:<br>
`Text (String data, {Key? key, TextStyle? style, TextAlign? textAlign, TextOverflow? overflow, int? maxLines, Color? selectionColor})?`<br>
* Data ▶️ String: O texto que vai ser mostrado, entre aspas.
* maxLines ▶️ int:Uma forma opcional de definir um número máximo de linhas para o texto abranger, quebrando-o se for necessário. Se ele passar do limite ele vai "estourar" de forma definida pelo **Overflow**.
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

## Código no aplicativo
![Screenshot_20240604-233759](https://github.com/KauanJesusJD/GunFightAPP/assets/127852225/08f46a4f-5a20-453d-884b-4e44fa6d2319)
![Screenshot_20240604-233754](https://github.com/KauanJesusJD/GunFightAPP/assets/127852225/3b21b8db-afa0-4ec7-ac39-3a9b7121762a)
![Screenshot_20240604-233649](https://github.com/KauanJesusJD/GunFightAPP/assets/127852225/ed1b51ed-759a-4274-aa52-49888a67c353)
![Screenshot_20240604-233643](https://github.com/KauanJesusJD/GunFightAPP/assets/127852225/bfdb28f3-9a84-4f15-9018-757ec004b260)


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

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Aqui o botão também será usada de forma simples, sendo usado somente para a navegação entre as paginas do aplicativo (Menu, Design e Empresa). Sempre haverá dois deles em cada tela, com uma tag hero diferente cada um e sempre mudando o local onde ele vai enviar o usuário dependendo da pagina que ele estiver, sendo esse o gatilho quando ele for pressionado. Sua cor de fundo será preto e a borda amarela, com o formato retangular. Quando ele for pressionado ou estiver sendo pressionado ira ser preenchido com a cor laranja. Além disso ele será usado para trocar as imagens na pagina de desing, onde se tem um conjunto de imagens do arcade para serem mostradas.

## Código no aplicativo
![Screenshot_20240604-233750](https://github.com/KauanJesusJD/GunFightAPP/assets/127852225/2bb83610-3ddf-45df-b28e-9784411fc046)
![Screenshot_20240604-233744](https://github.com/KauanJesusJD/GunFightAPP/assets/127852225/0e1a4320-b289-453f-ac1e-5c11476b3573)
![Screenshot_20240604-233727](https://github.com/KauanJesusJD/GunFightAPP/assets/127852225/0c582445-faff-4ab5-b1ce-28d062dd76cf)
![Screenshot_20240604-233744](https://github.com/KauanJesusJD/GunFightAPP/assets/127852225/0d2562d1-77dd-4209-a42b-ed026bd8a12c)
![Screenshot_20240604-233659](https://github.com/KauanJesusJD/GunFightAPP/assets/127852225/f0327568-afe9-4732-a941-8d3660072924)


# Image class
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Assim como seu nome diz, ele é um Widget que mostra uma imagem. Dependendo da forma que você quiser colocar uma imagem, ou seja, de onde você vai tirar a fonte dessa imagem, diferentes construtores podem ser usados. Aqui as imagens virão do **image.file** que são obtido de imagens já baixadas no computador. Os suportes de arquivos desse tipo suportados são:JPEG, PNG, GIF, Animated GIF, WebP, Animated WebP, BMP, e WBMP. Ele é construido da seguinte forma:<br>
`Image.file(File file, {Key? key, double scale = 1.0, ImageFrameBuilder?  semanticLabel, bool excludeFromSemantics = false, double? width, double? height, Color? color, <double(https://api.flutter.dev/flutter/dart-core/double-class.html)>? opacity, BlendMode? colorBlendMode, BoxFit? fit, AlignmentGeometry alignment = Alignment.center, ImageRepeat repeat = ImageRepeat.noRepeat, Rect? centerSlice, bool matchTextDirection = false, bool(gaplessPlayback = false, bool isAntiAlias = false, FilterQuality filterQuality = FilterQuality.low, int? cacheWidth, int? cacheHeight})`<br>
* alignment → AlignmentGeometry: Alinhar a imagem conforme suas bordas.
* color → Color?: Se não nulo, essa cor se mixará com cada pixel da imagem.
* colorBlendMode → BlendMode?:Usado para combinar a cor com a imagem.
* excludeFromSemantics → bool:Se deve excluir essa imagem da semântica.
* frameBuilder → ImageFrameBuilder)?: Um construtor para criar o widget que representa a imagem.
* height → double?: Se não nulo, requer que essa imagem tenha essa altura especifica em pixels.
* image → ImageProvider<Object>: A imagem a ser mostrada.
* semanticLabel → String?:Uma descrição em texto da imagem.
* width → double?: Se não nulo, requer que essa imagem tenha essa largura especifica em pixels.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Assim como os outros dois, esse também e utilizado de forma simples, onde utilizamos imagens baixadas em nossos computadores e colocamos no aplicativo alinhado no centro e com uma pequena descrição em cada imagem.

## Código no aplicativo
![Screenshot_20240604-233526](https://github.com/KauanJesusJD/GunFightAPP/assets/127852225/83f345ef-93e5-4015-ad74-59db9841e911)

# Column class
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Um widget que disponhe seus "Children" de uma maneira vertical. Esse widget não habilita a função de scrollar mesmo que os elementos passem a tela, sendo considerado um erro se isso acontecer. A sua construção pode ser feita da seguinte forma:<br>
`Column({Key? key, MainAxisAlignment mainAxisAlignment = MainAxisAlignment.start, MainAxisSize mainAxisSize = MainAxisSize.max, CrossAxisAlignment crossAxisAlignment = CrossAxisAlignment.center, TextDirection? textDirection, VerticalDirection verticalDirection = VerticalDirection.down, TextBaseline? textBaseline, List<Widget> children = const <Widget>[]})`<br>
* children → List<Widget>:Os widgets embaixo desse widget na "arvore"
* clipBehavior → Clip: O conteúdo vai ser clipado ou não dependendo dessa opção.
* crossAxisAlignment → CrossAxisAlignment:Como os elementos devem ser colocados junto com seu eixo.
* direction → Axis:A direção a usar como principal eixo.
* mainAxisSize → MainAxisSize:Quanto de espaço deve ser ocupado no eixo principal.
* textBaseline → TextBaseline?:Se os itens estão de acordo com sua linha de base, qual linha de base usar.
* textDirection → TextDirection?:Determina a ordem a deixar os elementos horizontalmente e como um "inicio" e "fim" nessa direção.
* verticalDirection → VerticalDirection: Mesma explicação do item acima porem na vertical.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Usado no aplicativo para deixar todos os elementos no meio da tela.



# Theme class
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Aplica um tema para os widgets descendentes, descrevendo suas cores e tipografia da aplicação.Eles obtém o tema atual do objeto **ThemeData** usando do **Theme.of**. Ele e montado da seguinte forma:<br>
`Theme({Key? key, required ThemeData data, required Widgetchild})`<br>
* child → Widget:O widget  abaixo desse widget na "arvore"
* data → ThemeData: Especifica a cor e a tipografia usado nos widgets descendentes.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Usado para padronizar a cor e a fonte dos textos. Deixando a cor nos padrões amarelo e preto e a fonte como algo de videogame antigo.

# Stack class
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Um widget que posiciona seus elementos dentro dos cantos de sua caixa. Sendo útil para conseguir posicionar de melhor elementos dentro de outros elementos dentro dele mesmo. Cada elemento desse Widget está sempre posicionado ou não posicionado, e eles seguem uma ordem de algoritmo. Ele é montado da seguinte forma:<br>
`Stack({Key? key, AlignmentGeometry alignment = AlignmentDirectional.topStart, TextDirection? textDirection, StackFit fit = StackFit.loose, Clip clipBehavior = Clip.hardEdge, List<Widget> children = const <Widget>[]})`<br>
* alignment → AlignmentGeometry:Como deve ser alinhado os elementos não posicionados e os elementos parcialmente posicionados na caixa.
* children → List<Widget>:O widget  abaixo desse widget na "arvore".
* clipBehavior → Clip: O conteúdo vai ser clipado ou não dependendo dessa opção.
* fit → StackFit: Como definir o tamanho de elementos não posicionados na caixa.
* textDirection → TextDirection?:A direção que o texto vai seguir no alinhamento.<br>
**Exemplo de uso**<br>
`Stack(
  children: <Widget>[
    Container(
      width: 100,
      height: 100,
      color: Colors.red,
    ),
    Container(
      width: 90,
      height: 90,
      color: Colors.green,
    ),
    Container(
      width: 80,
      height: 80,
      color: Colors.blue,
    ),
  ],
)`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Usado nas caixas de texto do aplicativo em relação ao plano de fundo. Posicionando o plano de fundo atrás, a caixa de texto e as imagens na frente e o texto mais na frente ainda.

# Container class
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Um widget comum que combina pintura, posicionamento e dimensionamento de widgets. Um container encobre o elemento com **padding** e adiciona restrições a mais nele e dai o container e envolto em mais espaço vazio que e descrito como a **margem**. Container sem um elemento dentro dele tentam cobrir a maior quantidade espaço possível. Em tese um container cria uma cobertura envolta de algum elemento da tela ou não, podendo ser usado principalmente para criar retângulos e quadrados. Ele é montado da seguinte forma:<br>
`Container({Key? key, AlignmentGeometry? alignment, EdgeInsetsGeometry? padding, Color? color, Decoration? decoration, Decoration? foregroundDecoration, double? width, double? height, BoxConstraints? constraints, EdgeInsetsGeometry? margin, Matrix4? transform, AlignmentGeometry? transformAlignment, Widget? child, Clip( clipBehavior = Clip.none})`<br>
* alignment → AlignmentGeometry?:Alinha o elemento dentro do container.
* child → Widget?:O **child** (elemento) contido no Container.
* color → Color?: A cor a ser pintada atrás do elemento.
* constraints → BoxConstraints?:Restrições a mais a ser adicionadas no elemento contido.
* decoration → Decoration?:A decoração atrás do elemento contido.
* foregroundDecoratio → Decoration?:A decoração na frente do elemento contido.
* margin → EdgeInsetsGeometry?:O espaço vazio que cobre o elemento e a decoração.
* padding → EdgeInsetsGeometry?:Um espaço vazio dentro da **decoração**. Se tiver algum elemento dentro, ele vai ficar dentro dessa "margem".
* transform → Matrix4?:A transformação para aplicar na matriz antes de "pintá-la" no container.
* transformAlignment → AlignmentGeometry?:O alinhamento da origem, relativa para o tamanho do container, se o transform estiver especificado.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Apesar de sua complexidade, aqui ele será usado somente para servir como um retângulo para ficar por de trás do texto, simulando uma caixa de dialogo dos videogames antigos.



# VideoElement class
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Um Widget para conseguir inserir um vídeo no aplicativo. Este Widget e bem mais detalhado do que os outros acima, e é difícil estabelecer os parâmetros que nem acima, então será demonstrado somente sua implementação no código.<br>
`factory VideoElement() => JS<VideoElement>(
    'returns:VideoElement;creates:VideoElement;new:true',
    '#.createElement(#)',
    document,
    "video");`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Utilizado para demonstrar o vídeo do Gun Fight na pagina de Design.