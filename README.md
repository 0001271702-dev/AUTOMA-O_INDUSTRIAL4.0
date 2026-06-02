1- VARIAVEL:É uma símbolo que representa um valor que pode mudar ou que ainda é desconhecido.
na matemática ela representa um valor arbitrário ou desconhecido.
na programação:ela funciona como um espaço de memória do computador para armazenar dados como um texto,uma condição ou número.
  CONSTANTE: É algo que não sofre alteração, ela permanece firme, inalterável, ou então se repete sem interrupições de forma continua.
na matemática e na física ela é valor fixo que não varia em um cálculo, lei científica ou expressão.
na programação:Ao contrário de uma variavel, ela se refere a um dado de valor predefinido e não poderia ser alterado durante a execução do programa.
2- O comando " leia " é a princpal instrução de entrada de dadosnos algoritmos escritos. Ele é responsável por ler os daods digitados pela pessoa no teclado e armazená-los na memoria do computador dentro de uma variável.
o inteiro, real e cadeia é crucial porque eles determinam quanta memória será reservada e quais eoperações lógicas ou matemáticas o computador poderá realizar com esse valor.
3-Os operadores lógicos (e/ou/não) são as regras fundamentais de decisão usadas tanto na segunrança lógica quanto nos circuitos elétricos e sensores físicos.
E:exige que todas as condições sejam verdadeiras.
Exemplo: Na máquina para um robô industrial ligar, a porta de proteção E e o botão de emergência precisam estar desligados(desativados).
OU: Exige que pelo menos uma condição seja verdadeiras.
Exemplo: Em máquinas, um alarme dispara se o sensor de movimento detectar alguém OU se a porta for forçada.
NÃO: Inverte o estado da condição, ele transforma verdadeiro em falso e vice-versa.
Exemplo: Na máquina, o sistema verifica se a porta NÃO está destravada. E a trava falhar (falso), ele não permite a operação.
4-  Uma estrutura de repetição ( ou loop) é um bloco que executa as mesmas instruções várias vezes até que uma condição específica seja atingida. 
Na programação de automação industrial, ela evita que o desenvolvedor reescreva a mesma linha de comando para cada item idêntico da produção.
Na condição de parada: Um teste lógico que determina o fim do ciclo.
ITERADOR OU CONTADOR: Um elemento que muda cada ciclo para aproximar o sistema do fim.
BLOCO DE AÇÕES: As tarefas repetitivas que a máquina deve executar a cada loop.
AUTOMAÇÃO DE FLUXO:A capatcidade de processar grandes volumes de dados ou peças com poucas linhas de codigos.
5- A diferença prática está em saber ou não o número exato de repetições antes do laço começar.
laço PARA: Usado quando a quantidade de repetições é fixa e conhecida antes do inicio.
laço ENQUANTO: Usado quando a repetição depende de uma condição externa que pode mudar em algum momento.
6- (como o laço ENQUANTO) Um loop infinito acontece quando uma estrutura de repetição nunca atinge sua condição de parada, fazendo com que o código execute o mesmo
bloco de instruções indefinidamente.
Na computação tradicional, isso pode apenas travar um aplicativo. Porém , em um software industrial, as consequências são perigosas e físicas.
ESTOURO DO TEMPO DE VARREDURA: Os controladores industriais rodam em ciclos ultra-rápidos, geralmente entre 1-20 milissegundos para ler sensores e atualizar saídas.
PERDA DE CONTROLE DE SENSORES: Enquanto o processador está preso no loop, ele para de ler os outros sensores da máquina. Se um operador colocar a mão em uma área 
de risco ou um botão de parada for acionado. o software simplesmente não vai ler o comando.
COMANDOS FÍSICOS PRESOS: Se uma saída digital foi ativada logo antes do loop infinito, ela vai continuar ligada. Isso pode causar colisões mecânicas, superaquecimento ou 
explosões.
TRAVAMENTO DE REDES INDUSTRIAIS: O controlador para de responder aos sistemas supervisórios e a outras máquinas da linha de montagem, gerando
um efeito dominó de falhas na fábrica.
7- Os operadores de dívisão inteira (/) trabalham juntos para fatias números grandes em caixas, posições exatas ou paletes. Enquanto a divisão inteira
diz quantos lotes cheios foram formados, o módulo diz quantas peças restaram fora de um lote completo.
8-A identação é a aplicação de tubulações ou espaços no início de uma linha de código para demonstrar, visualmente, a hierarquia e o aninhamento das instruções.
Em projetos colaborativos, onde várias pessoas mexem no mesmo arquivo, ela deixa de ser um capricho estético e passa a ser uma ferramenta de produtividade e segurança.
9-A estrutura condicional composta SE/SENÃO funciona como uma bifurcação no trânsito: ela obriga o software da máquina a tomar uma de duas decisões possíveis,
dependendo do estado atual de um sensor.
Diferente de uma condição simples, a composta garante que a máquina tenha um comportamento ativo e controlado para ambas as situações.
10- No ambiente profissional, documentar o código com comentários é o que diferencia um projeto sustentável de uma "bomba-relógio". Em sistemas industriais e de
engenharia de software, o código será lido, alterado e corrigido por dezenas de profissionais diferentes ao longo de anos..






  
