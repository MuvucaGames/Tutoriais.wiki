# Introdução

Nos primórdios, uma equipe de desenvolvimento trabalhava de forma rustica, programando com o notepad e compartilhando o trabalho com a equipe via disquete (ewwww). Imagina o trabalho de juntar manualmente dois códigos que se complementavam, porém feitos por duas pessoas distintas. É de se imaginar que dava um certo trabalho.

Com o tempo vieram novas tecnologias para ajudar o pobre programador em suas tarefas diarias, como IDEs (ferramentas de desenvolvimento que substituem absolutamente o notepad na hora de programar) e também vieram ferramentas de versionamento. E é exatamente sobre esta última ferramenta que este guia irá se direcionar.

## O que é uma ferramenta de versionamento?

De forma sucinta, é uma ferramenta que gerencia toda a vida de um dado projeto, guardando o histórico, ou versão, de cada documento do projeto. Lembrando que documento pode ser qualquer coisa, uma imagem, um código, um pdf, etc.

## E onde o GIT entra nesta histórica?

O GIT é uma ferramenta de versionamento amplamente utilizada em projetos com grande número de colaboradores, sem contar que é a plataforma na qual roda o GITHUB, serviço online que provê um servidor GIT gratuito para projetos opensource. Assim sendo, este será a ferramenta utilizada no projeto. 

Agora, sem mais delongas, vamos ao real tutorial de como utilizar o GIT.

# Básico sobre GIT

## A estrutura básica do GIT

O GIT trabalha com um servidor principal, o que no nosso caso será github, e inúmeros sub-servidores, para cada um que estiver trabalhando no projeto. A idéia é que tu tenha um servidor em sua máquina e que vá trabalhando nele, e quando tiver terminando teu trabalho, tu suba suas alterações então para o servidor principal. Difícil de entender? Então deixe-me ver se uma imagem ajuda:

![Estrutura do Git](https://raw.githubusercontent.com/MuvucaGames/Tutoriais/master/imagens/EstruturaGit.png)

Cada um destes servidores, é chamado de repositório e te da direito a manter um histórico de versões de seus documentos. 

## Comandos e conceitos básicos (sopa de letrinhas)

Antes de explicar para vocês qual o fluxo para se trabalhar no GIT, vou passar rapidamente pelos principais comandos e conceitos da ferramenta. Se agora ficar um pouco confusão, continue a leitura nas próximas seções e sinta-se livre para voltar a esta seção quando desejar. Ah sim, estarei utilizando o termo em inglês, pois é o termo mais utilizado no ramo. Enfim, vamos lá:

* **Clone:** Não, não voltamos a tentativa de clonar o seres vivos, este comando serve para criar um repositório na sua máquina local que seja uma cópia de um repositório em um servidor, no caso o github. Em outras palavras, o comando **clone** faz download do código que está no servidor, mas ao mesmo tempo cria um repositório na sua máquina. Lembra da imagem da estrutura di GIT? Então, com este comando você está criando uma nova caixinha "Repositório local (Desenvolvedor" na sua máquina.
* **Branch:** Branch seria uma vertente do teu código. O melhor paralelo que posso usar explicar, seria **Universos paralelos**! Uma branch seria um universo paralelo onde o seu arquivo/diretório existe. Isto também é um comando, e quando este comando é executado adivinha? Exato, você cria um novo **Universo paralelo**! (E ainda dizem que minha profissão não é divertida hahahahaha) Esse novo **Universo paralelo** irá conter um novo código enquanto na principal vertente, chamada **master**, o código pode continuar a "vida" normalmente.
* **Checkout:** Este comando serve para você escolher em qual **Branch** (ou **Universo paralelo** hehe) você está agindo agora. Ou seja, você configura qual a **Branch vigente** no **Repositório local**.
* **Add:** Este comando adiciona um arquivo ou diretório no **Repositório local**, na **Branch vigente** do mesmo, é como você disesse pro repositório "Hey repositório, eu tenho um arquivo/diretório novo aqui e quero que você guarde ele para mim, segura ele, mas não guarda ainda não tá?". Repare que o repositório não terá ainda teu arquivo, ele apenas saberá que ele existe.
* **Commit:** Agora sim, você está entregando o arquivo/diretório para que o repositório guarde-o. Mas novamente, vale notar que este arquivo só está **versionado** (guardado), no **Repositório local**, na **Branch vigente**.
* **Pull:** Este comando baixa os documentos mais atuais do servidor, no caso o github, para o **Repositório local** e **Branch vigente** (eu sei, ta ficando repetitivo esta combinação de palavras, mas é importante enfatizar isso hehe).
* **Push:** E agora, não menos importante, o grande comando **push**. Este comando é semelhante ao comando **commit**, mas agora ele envia tudo que está no seu **Repositório local** e **Branch vigente** para o repositório do servidor (github). Ou seja, só após você executar este comando é que as pessoas do projeto conseguirá ver o que tu fez até então!

E esses são os principais comandos e conceitos do GIT. Agora que sabemos o que cada um significa, temos que ver como que eles funcionando na prática, certo? Então segure-se bem e me acompanhe ;P