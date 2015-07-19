# Unity3D Best Practices #

Aqui serão descritas as melhores praticas para usar Unity 3D, que foram copiadas e adaptadas de alguns sites, na maioria de [Glen Stevens](http://www.glenstevens.ca/unity3d-best-practices/)

##Process##

**Cada membro do time deve manter uma segunda copia do projeto para testes** se o time estiver usando controle de versionamento (Git, por exemplo). Quando mudanças forem realizadas no projeto, essa segunda copia (copia limpa) deve ser atualizada e testada. Ninguém deve fazer alterações nas suas copias limpas. Elas são especialmente importantes quando se trata de verificar Assets que estão faltando.

##Organização da Scene##

**Game Object vazios (empty game objects) nomeados devem ser usados como pastas nas Scenes.** Scenes que são organizadas com cuidado facilitam a procura de Objects.



**Coloque os Prefabs e as pastas (Empty Game Object) nas coordenadas 0 0 0.** Se a Transform não é especificamente usada no posicionamento de um Object, esse deve estar na origem (x= 0, y= 0, z= 0). Deste modo tende-se a ter menos perigo de encontrar problemas com posicionamento local e global, tornando o código mais simples.



**Coloque o chão do World na coordenada y = 0.** Isso facilitara na hora de colocar objetos no chão, e o World poderá ser tratado como 2D (quando apropriado) na lógica, na inteligência artificial e física do jogo.


**Faça o jogo rodar a partir de todas as Scenes.** Isso reduzira dramaticamente o tempo dos testes. Para fazer rodar de todas as Scenes duas coisas são necessárias:

Primeiro, forneça uma maneira de simular qualquer informação necessária de Scences previamente carregadas, se essas não estiverem disponíveis.

Segundo, Objects que devem existir através de diferentes Scenes, devem ser invocados da seguinte maneira:



```C#
myObject = FindMyObjectInScene();

if (myObjet == null){
    myObject = SpawnMyObject();
}
```

##Arte##


**Coloque o pivô dos personagens e objetos que ficam de pé em suas bases, não nos seus centros.** Isso facilita na hora de colocar os objetos no chão com precisão. Também ajuda na lógica de um jogo 3D, podendo ser tratado como um 2D, se possível.

**Crie todas as Meshes olhando para a mesma direção (eixo Z positivo ou negativo).** Isso se aplica para todas as Meshes que tenham o conceito de direção, por exemplo, personagens. Muitos algoritmos serão simplificados se todos encararem a mesma direção originalmente.

**Use a escala certa desde o princípio.** Quando criar as artes, faca de forma com que elas possam ser diretamente importadas sem precisar modificar a escala (scale transform x=1, y=1, z=1).  Use o cubo padrão do Unity para fazer comparações de escala. Escolha uma razão entre a escala global para unidade do Unity, e guarde-a durante o resto do desenvolvimento.

**Faça um objeto plano** para usar com componentes GUI e partículas criadas manualmente. Faça o lado plano virado para o z-axis para facilitar o billboarding (colocar textura, imagem, etc) e a construção de uma GUI.

**Crie e use artes de teste**

- Marcas quadradas para os Skyboxes (Céu).
- Um grid.
- Varias cores lisas para teste de sombreamento: branco, preto, 50% cinza, vermelho, verde, azul, magenta, amarelo e ciano.
- Gradientes para teste de sombreamento: preto para branco, vermelho para verde, vermelho pra azul, verde pra azul.
- Quadriculado de branco e preto.
- Mapas suaves e acidentados.
- Equipamentos de iluminação (lighting rig) , como prefab, para configurar rapidamente as Scene de testes.


##(WIP)Prefabs##

**Use Prefabs para tudo.** Os únicos objetos na Scene que não são Prefabs devem ser pastas(Empty Game Object). Até mesmo objetos únicos que devem ser _usados somente uma vez_ devem ser Prefabs. Isso facilita na hora de fazer modificações que não necessitam mudanças na Scenes.

**Use prefabs separados para especialização; não especialize instâncias.** Se você tiver dois tipos de inimigos e eles apenas se diferenciam pelas propriedades, faça prefabs separados para as propriedades e ligue a eles. Isto deixa possível:

* fazer mudanças para cada tipo em um mesmo lugar
* fazer mudanças sem ter que mudar a scene.

Se você tiver muitos tipos de inimigos, a especialização ainda assim não devem ser feitas na instância no editor. Uma alternativa é fazer processualmente, ou usando um arquivo central ou prefab para todos os inimigos. Um simples campo dropdown pode ser usado para diferenciar os inimigos, ou um algoritmo baseado na posição do inimigo ou o progresso do player.

**Ligue prefabs aos prefabs; não ligue instancias às instâncias.** As ligações aos prefabs são mantidos quando arrastar um prefab na scene; ligações entre as instâncias não. Ligar as prefabs sempre que possível reduz a configuração da scene e reduz a necessidade de mudanças nas scenes.

**Sempre que possível, estabeleça automaticamente as ligações entre as instâncias.** Se você precisa ligar as instâncias, estabeleça as ligações com programação. Por exemplo, o prefab do player pode registrar-se como o _GameManager_ quando iniciar, ou o _GameManager_ pode achar a instancia do prefab do player quando iniciar.

**Não coloque os meshes como raiz dos prefabs se você vai adicionar outros scripts.** Quando você faz um prefab de um mesh, primeiro coloque o mesh em um _Game Object_ vazio e faça esse ser a raiz. Coloque os scripts na raiz, não no nó do mesh. Deste jeito é muito mais fácil trocar o mesh por outro mesh sem perder os valores que você marcou no inspector.

**Use Prefab com ligações como uma alternativa a prefabs aninhados.** O Unity não suporta o aninhamento de prefabs e as soluções de terceiros podem ser perigosas quando se trabalha em equipe, pois o relacionamento entre os prefabs aninhados não é óbvio.

**Use processos seguros para ramificar prefabs.** A explicação usa o prefab de Player como um exemplo.

Faça uma mudança arriscada no prefab do Player como a seguir:

1. Duplique o prefab do player.
2. Renomeie a cópia como __Player_Backup.
3. Faça as mudanças no prefab do player.
4. Se tudo funcionar, delete o __Player_Backup.

Não renomeie a cópia como Player_new e faça as mudanças nele!

Algumas situações são mais complicadas. Por exemplo, certa mudança pode envolver duas pessoas, e seguir o processo acima pode parar o trabalho na scene para todo mundo até que a segunda pessoa termine. Se for rápido o suficiente, ainda assim utilize o processo acima. Para mudanças que demorem mais, o processo a seguir pode ser utilizado:

1. Pessoa 1:
- Duplique o prefab do Player.
- Renomeie-o para __Player_WithNewFeature ou __Player_ForPerson2.
- Faça as mudanças na cópia e faça um commit/mande para a Pessoa 2.
2. Pessoa 2:
- Faça as mudanças no novo prefab.
- Duplique o prefab do Player e renomeie como __Player_Backup.
- Arraste a instância __Payer_withNewFeature para a Scene.
- Arraste a instância para o prefab original do Player.
- Se tudo funcionar, delete o __Player_Backup e o __Player_WithNewFeature.


##Time (Tempo)##

**Mantenha sua própria classe Time para realizar pausas mais facilmente.** Utilize Time.DeltaTime e Time.TimeSinceLevelLoad para 'contabilizar' pausas e TimeScale. Isto exigirá disciplina dos programadores, mas tornará as coisas mais fáceis e organizadas em longo prazo, especialmente quando executado de locais diferentes (Ex: animações de interfaces, e animações de jogo).

##Spawning Objects##

**Não deixe objetos 'Spawnados' quebrar sua hierarquia ao executar o jogo** Defina o objeto de cena como 'pai hierárquico' dele para ser mais fácil encontrá-lo quando o jogo está em execução. Este objeto pode ser vazio ou até mesmo um Singleton, para facilitar o acesso via código.

##Design de Classes##

**Use *singletons* por conveniencia**. A classe a seguir fará de qualquer classe herdada um *singleton* automaticamente:


    public class Singleton<T> : MonoBehaviour where T : MonoBehaviour
    {
       protected static T instance;

       /**
          Returns the instance of this singleton.
       */
       public static T Instance
       {
          get
          {
             if(instance == null)
             {
                instance = (T) FindObjectOfType(typeof(T));

                if (instance == null)
                {
                   Debug.LogError("An instance of " + typeof(T) +
                      " is needed in the scene, but there is none.");
                }
             }

             return instance;
          }
       }
    }

*Singletons* são úteis para *managers*, como ***ParticleManager*** or ***AudioManager*** or ***GUIManager***.

- Evite usar *singletons* para instâncias únicas de *prefabs* que não são *managers* (como *Player*). Não aderir a este princípio complica hierarquias de herança, e torna certos tipos de mudança mais difíceis. Ao invés disso, mantenha referências a elas no seu *GameManager* (ou outra classe Divina apropriada ;-) )
- Defina propriedades e métodos estáticos para variáveis públicas e métodos que são utilizados frequentemente de fora da classe. Isso permite que você escreva *GameManager.Player* ao invés de *GameManager.Instance.player*

**Para componentes, nunca faça variáveis públicas que não devam ser ajustadas no *inspector* **. Do contrário, elas *serão* alteradas pelo *designer*, especialmente se não for claro o que ela faz. Se parecer inevitável, use a *tag* **[HideInInspector]**. Não torne as coisas públicas para que elas apareçam no inspector. Apenas propriedades ou membros que você quer alterar de fora de sua classe devem ser públicos. Ao invés disso, utilize o atributo *[SerializeField] (@SerializeField)* para tornar variáveis visíveis no inspector. Se você tem alguma coisa que necessita ser pública mas não editável pelo designer, então utilize [HideInInspector] (@HideInInspector). Ainda sobre isso, não torne coisas públicas apenas por diversão. Quanto mais funções públicas e variáveis membro você tiver em uma classe, mais coisas são exibidas na lista *drop-down* quando você acessá-la. Deixe tudo limpo.

**Separe a interface da lógica do jogo**. Isso é basicamente o padrão *MVC*.

*Qualquer* *input controller* deve apenas dar comandos aos componentes apropriados para informá-los que o *controller* foi acionado. Por exemplo, na lógica do *controller*, o *controller* poderia decidir quais comandos enviar baseado no estado do Jogador. Mas isso é ruim (por exemplo, isso levaria a lógica duplicada se mais *controllers* forem dicionados). Ao invés disso, o objeto Jogador deve ser notificado da intenção de mover para frente, e então, baseado em seu estado atual (lentidão ou atordoamento, por exemplo) alterar a velocidade do jogador na direção correta. *Controllers* devem apenas fazer coisas relacionadas ao seu próprio estado (o *controller* não muda o estado se o jogador muda o estado; portanto, o *controller* não deve saber o estado do jogador de forma alguma). Outro exemplo é a mudança de armas. A forma correta de fazê-lo é com um método em ***PlayerSwitchWeapon(Weapon newWeapon)***, que o *GUI* pode chamar. O *GUI* não deve manupular transformações e *parents* e todas essas coisas.

*Qualquer* componente de interface só deve manter dados e processamento relacionado ao seu próprio estado. Por exemplo, para mostrar um mapa, o *GUI* pode computar o que mostrar baseado nos movimentos do jogador. No entando, isso é dado do estado do jogo e não pertence ao *GUI*. O *GUI* deve apenas mostrar o dado do estado do jogo, que deve ser mantido em outro lugar. Os dados do mapa devem ser mantidos em outro lugar (no *GameManager*, por exemplo).

*Objetos de Gameplay* não devem saber praticamente nada sobre o *GUI*. A única exceção é o comportamento de pausa, que deve ser controlado globalmente através de *Time.timeScale* (o que também não é uma boa idéia... veja). Objetos de *Gameplay* devem saber que o jogo está pausado. Mas só isso. Portanto, não há ligação entre os componentes *GUI* para elementos de *gameplay*.

No geral, se você deletar qualquer das classes *GUI*, o jogo ainda deve compilar.

Você deve ser capaz de re-implementar o *GUI* e o *input* sem precisar escrever qualquer nova lógica de jogo.

**Separe estado de variáveis-atalho**. Variáveis-atalho são usadas para velocidade e conveniência e podem ser recuperadas do estado. Separando-as você torna mais fácil:

- salvar o estado do jogo, e
- debugar o estado do jogo.

Uma forma de fazer isso é definir uma classe *SaveData* para cada classe de lógica do jogo.

    [Serializable]
    PlayerSaveData
    {
       public float health; //public for serialisation, not exposed in inspector
    }

    Player
    {
       //... bookkeeping variables

       //Don’t expose state in inspector. State is not tweakable.
       private PlayerSaveData playerSaveData;
    }

**Não use strings para qualquer coisa além de mostrar texto.** Em particular, não use strings para identificar objetos ou prefabs etc. Uma infeliz exceção são as animações, que geralmente são acessadas com seus nomes em *string*.

**Evite usar arrays públicas acopladas a índices.** Por exemplo, não defina um *array* de armas, um *array* de balas, um *array* de partículas, em que seu código fique assim:


    public void SelectWeapon(int index)
    {
       currentWeaponIndex = index;
       Player.SwitchWeapon(weapons[currentWeapon]);
    }

    public void Shoot()
    {
       Fire(bullets[currentWeapon]);
       FireParticles(particles[currentWeapon]);
    }

O problema aqui não está tanto no código, mas em atribuir valores no *inspector* sem cometer erros.

Ao invés disso, defina a classe que encapsula as três variáveis e então faça um array disso:


    [Serializable]
    public class Weapon
    {
       public GameObject prefab;
       public ParticleSystem particles;
       public Bullet bullet;
    }

O código fica mais limpo, e mais importante, é mais difícil cometer erros ao setar os dados no *inspector*

**Evite usar arrays para estruturas que não sejam sequências.** Por exemplo, o jogador pode ter três tipos de ataque. Cada um usa a arma atual, mas gera balas diferentes e comportamente diferente.

Você pode ficar tentado a jogadar as três balas em um array, e então usar esse tipo de lógica:

    public void FireAttack()
    {
       /// behaviour
       Fire(bullets[0]);
    }

    public void IceAttack()
    {
       /// behaviour
       Fire(bullets[1]);
    }

    public void WindAttack()
    {
       /// behaviour
       Fire(bullets[2]);
    }

Enums podem fazer as coisas ficarem melhores no código...

    public void WindAttack()
    {
       /// behaviour
       Fire(bullets[WeaponType.Wind]);
    }

...mas não no *inspector*.

É melhor usar variáveis separadas para que os nomes ajudem a mostrar que conteúdo deve ser colocado. Use uma classe para tornar mais limpo.


    [Serializable]
    public class Bullets
    {
       public Bullet FireBullet;
       public Bullet IceBullet;
       public Bullet WindBullet;
    }

Isso assume que não existem outros dados *Fire*, *Ice* e *Wind*.

**Agrupe dados em classes serializáveis para tornar as coisas mais limpas no *inspector*.** Algumas entidades podem possuir dúzias de valores ajustáveis. Isso pode tornar um pesadelo a procura pela variável correta no *inspector*. Para deixar as coisas mais fáceis, siga esses passos:

- Defina classes separadas para grupos de variáveis. Torne-as públicas e serializáveis.
- Na classe primária, defina variáveis públicas de cada tipo definido acima.
- Não inicialize essas variáveis no *Awake* ou *Start*; já que são serializáveis, o Unity vai cuidar disso.
- Você pode especificar *defaults* como antes atribuindo valores na definição;

Isso agrupará variáveis em unidades retraíveis no *inspector*, o que é mais fácil de gerenciar.

    [Serializable]
    public class MovementProperties //Not a MonoBehaviour!
    {
       public float movementSpeed;
       public float turnSpeed = 1; //default provided
    }

    public class HealthProperties //Not a MonoBehaviour!
    {
       public float maxHealth;
       public float regenerationRate;
    }

    public class Player : MonoBehaviour
    {
       public MovementProperties movementProeprties;
       public HealthPorperties healthProeprties;
    }

**Tag/Layer**: Uma das primeiras coisas que você deve fazer é criar duas classes estáticas com suas *Tags* e classes para que você não bagunce as coisas com a problemática de  maiúsculas e minúsculas or coisas assim da memória.


**Tag/Layer**: Quando checar uma tag, use o método *CompareTag* no componente ou *GameObject*.

##Texto##

**Se você tem muita história em texto, coloque-os em um arquivo**. Não coloque-os em um campo para edição no inspector. Faça que seja fácil de alterar sem a necessidade de abrir o editor do Unity, e especialmente sem que seja necessário salvar a Scene.

**Se você planeja traduzir, separe todas as strings em um local.** Existem muitas formas de fazer isso. Uma maneira é definir um Text Class com um campo string público para cada string, com o padrão marcado como Inglês, por exemplo. Outras linguagens herdam essa classe e reescrevem os campos com suas próprias traduções equivalentes.

Técnicas mais sofisticadas (apropriada quando o campo de texto é muito grande e/ou o numero de linguagens é grande) vão ler uma planilha e entender qual é a string certa baseada na linguagem escolhida.

##Testando e Depurando##

**Faça seu próprio contador de FPS**. Sim. Ninguém sabe o que esse contador de FPS do Unity realmente mede, mas não é frame rate (frequência dos quadros). Programe o seu próprio assim o número pode corresponder com a intuição e inspeção visual.

**Crie um jeito de mostrar a posição do jogador no Mundo**. Isso facilita a identificação de bugs que ocorrem em um lugar especifico do mundo, o que deixa mais fácil de depurar.

**Implemente opções de depuração para facilitar os teste**. Alguns exemplos:

* Desbloquear todos os itens.
* Desativar os inimigos.
* Desativar a GUI.
* Fazer o player ser invencível.
* Desativar todo o gameplay.

**Para os grupos pequenos, faça um prefab para cada membro com opções de depuração.** Coloque algo para identificar o usuário em um arquivo que não irá para o commit e que seja lido quando rodar o jogo. Aqui o porquê:

* Os membros não mandam um commit com suas opções de depuração por acidente e afeta a todos.
* Mudar uma opção de depuração não afeta a scene.

**Mantenha a scene com todos os elementos do gameplay.** Por exemplo, todos os inimigos na scene, todos os objetos que se pode interagir, etc. Isto facilita o teste de funcionalidade sem que seja necessário jogar por muito tempo.

**Defina constantes para os botões de atalho de depuração e os mantenha em um só lugar.** Teclas de depuração não são normalmente (ou convencionalmente) processadas num mesmo local como o resto das teclas do jogo. Para evitar colisões de teclas de atalho, defina as constantes num mesmo lugar. Uma alternativa é processar todas as teclas no mesmo lugar independente de ser de depuração ou não (a desvantagem é que esta classe talvez necessite de referências extras para os objetos por causa disso).

##Documentação##

**Documente a sua configuração**. A maior parte da documentação deve ficar no código, mas certas coisas devem ser documentadas fora do código. Fazer os designers caçarem as configurações no código é perda de tempo. Configurações documentadas aumentam a eficiência (se os documentos estiverem atualizados).

Documente o seguinte:

* Uso da Layer (para colisão, culling e raycasting - essencialmente, o que deveria estar em casa layer).
* Uso de Tag.
* A Profundidade da GUI na Layer (o que deve aparecer acima de que).
* Configuração da scene.
* Preferências de idioma.
* Estrutura da Prefab.
* Layer de Animação.

##Padrão de Nomeação e Estrutura de Pastas##

**Siga uma convenção de nomeação e estrutura de pastas documentada.** Nomeação e estrutura de pastas consistentes deixam fácil de achar as coisas e imaginar o que são elas.

###Princípios Gerais de Nomeação###

1. Chame a coisa pelo que ela é. Um pássaro deve ser chamado de Pássaro.
2. Escolha nomes que podem ser pronunciados e lembrados. Se fizer um jogo sobre os Mayas não chame seu level de QuetzalcoatisReturn.
3. Seja consistente. Quando escolher um nome, use-o.
4. Use PascalCase como este: ComplicatedVerySpecificObject. Não use espaços, underlines ou hífens, sem exceções (veja a área de Nomeando Aspectos Diferentes de uma Mesma Coisa).
5. Não use números de versões ou palavras para indicar seu progresso (WIP, Final).
6. Não use abreviações: DVamp@W deve ser DarkVampire@Walk .
7. Use a terminologia descrita no documento de design (GDD): se no documento chamar a destruição de uma animação de _Die_, então use DarkVampire@Die e não DarkVampire@Death .
8. Mantenha o descritor mais especifico à esquerda: use DarkVampire e não VampireDark; PauseButton e não ButtonPaused. Deixando, por exemplo, mais fácil de achar o botão pause no _inspector_ se todos os botões não começarem com a palavra _Button_ (Muitas pessoas preferem o inverso, porque isso torna o agrupamento visual mais óbvio. No entanto, nomes não são para agrupamento, pastas sim. Nomes são para distinguir os objetos do mesmo tipo para que sejam encontrados de forma confiável e rápida).
9. Alguns nomes formam uma sequência. Use números nesses nomes, por exemplo: PathNode0.PathNode1. Sempre comece com 0 e não 1.
10. Não use os números em coisas que não formam uma sequência. Por exemplo: Bird0, Bird1 e Bird2 devem ser Flamingo, Eagle e Swallow.
11. Coloque dois underlines como um prefixo em objetos temporários: __Player_Backup.

###Nomeando Aspectos Diferentes de uma Mesma Coisa###

Use underlines entre o nome principal e a palavra que descreve o "aspecto". Por exemplo:

* **Estados dos botões GUI** EnterButton_Active, EnterButton_Inactive
* **Texturas** DarkVampire_Diffuse, DarkVampire_Normalmap
* **Skybox** JungleSky_Top, JungleSky_North
* **Grupos de LOD** DarkVampire_LOD0, DarkVampire_LOD1

Não use esta convenção apenas para distinguir entre tipos diferentes de itens, por exemplo Rock_Small, Rock_Large devem ser SmallRock, LargeRock.

###Estrutura###

A organização das Scenes, pastas do projeto e pastas dos scripts devem seguir um padrão similar.

####Estrutura de Pastas####

```
Materials
GUI
Effects
Meshes
   Actors
      DarkVampire
      LightVampire
      ...
   Structures
      Buildings
      ...
   Props
      Plants
      ...
   ...
Plugins
Prefabs
   Actors
   Items
   ...
Resources
   Actors
   Items
   ...
Scenes
   GUI
   Levels
   TestScenes
Scripts
Textures
GUI
Effects
...
```

####Estrutura da Scene####
```
Cameras
Dynamic Objects
Gameplay
   Actors
   Items
   ...
GUI
   HUD
   PauseMenu
   ...
Management
Lights
World
   Ground
   Props
   Structure
   ...
```

####Estrutura das pastas de Script####
```
ThirdParty
   ...
MyGenericScripts
   Debug
   Extensions
   Framework
   Graphics
   IO
   Math
   ...
MyGameScripts
   Debug
   Gameplay
      Actors
      Items
      ...
   Framework
   Graphics
   GUI
   ...
```

##Otimizações##

###Coloque suas consultas de componentes em cache###

Uma maneira simples de otimizar as consultas de componentes que acontecem com frequência é colocar o resultado em cache. Isto é útil para componentes que nunca mudam, mas são usados frequentemente.

por exemplo, quando você usa isso:

```
using UnityEngine;
using System.Collections;

public class example : MonoBehavior {
    void Update() {
        transform.Translate(0, 0, 5);
    }
}
```

Adicione:

```
using UnityEngine;
using System.Collections;

public class example : MonoBehaviour {
    Transform thisTransform;
    public new Transform transform {
        get {
            if (thisTransform == null) {
                thisTransform = base.transform;
            return thisTransform;
        }
    }
    void Update() {
        transform.Translate(0, 0, 5);
    }
}
```

O último código irá executar bem mais rápido já que o Unity não tem que achar o componente Transform no Game Object em todo frame. O mesmo se aplica para componentes de script, onde você usa GetComponent em vez de transform ou outra propriedade abreviada.

###Use Built-in Arrays###

Built-in arrays são **rápidos**, muito rápido, então os use.

Enquanto os ArrayList ou classes Array são fáceis de usar já que se pode adicionar elementos facilmente, eles não tem a mesma velocidade. Built-in Arrays tem tamanhos fixos, mas na maior parte do tempo se sabe antes o tamanho máximo e se pode preencher depois. A melhor coisa sobre built-in arrays é que eles incorporam diretamente os tipos de dados de structs em um buffer compacto, sem nenhum tipo de informação ou sobrecarga extra. Assim, iterar o cache é bem simples já que tudo é alinhado na memória.

Generic List (List<Object>) é também, aparentemente, muito rápido e deve ser utilizado em todo caso que se precise de algo dinamico como um ArrayList.

```
using UnityEngine;
using System.Collections;

public class example : MonoBehaviour {
    private Vector3[] positions;
    void Awake() {
        positions = new Vector3[100];
        int i = 0;
        while (i < 100) {
            positions[i] = Vector3.zero;
            i++;
        }
    }
}
```

###Não chame uma função desnecessariamente###

A melhor e mais simples de todas as otimizações é ter menos trabalho. Por exemplo, quando um inimigo esta distante é, na maioria das vezes, perfeitamente aceitável colocá-lo para "dormir". Isto é, não fazer nada até que o player chegue perto.

Use triggers. Uma simples esfera com um trigger pode fazer maravilhas. Você tem chamadas OnTriggerEnter/Exit quando saindo da influência da esfera que quiser

```
using UnityEngine;
using System.Collections;

public class example : MonoBehaviour {
    void OnTriggerEnter(Collider c) {
        if (c.CompareTag("Player"))
            enabled = true;
    }
    void OnTriggerExit(Collider c) {
        if (c.CompareTag("Player"))
            enabled = false;
    }
}
```

**Não use Enum.ToString() para converter de um Enum para uma string.** Enums não são muito confiáveis em questão de velocidade quando se faz isso. Você deve, em vez disso, usar Enum.GetName(typeof(AttackType), AttackType.Melee); Os testes mostram que Enum.GetName é duas vezes mais rápida do que toString.

**Quando converter uma variável use o posfixo "as type" em vez de pré fixar com (type), pois isso é mais rápido.** Embora se perca a checagem automatica de valores nulos. Lembre que você não precisa converter se estiver usando o metodo genérico GetComponent.

**Não use GameObject.Find para encontrar algo, em vez disso, faça-o como um SerializeField e arraste-o lá se possível.** Seus designers vão te amar por isso no final, mesmo sendo chato de configurar as vezes.

**Deixe que os métodos OnBecameVisible e OnBecameInvisible do MonoBehavior sejam seus amigos.**

**Não acione exceções em erros, eles são lentos.**

**A classe Transform herda de IEnumerable, o que significa que voce pode facilmente iterar pelos filhos em um foreach.** Apenas lembre que sentenças de foreach declaram uma variável que é adicionada à memória e essa memória não será esvaziada no IOS, então isto causa falha de memória.

**Se um dia criar meshes ou texturas dinamicas, tenha certeza de marca-lás como "HideFlads.DontSave", ou você verá a mensagem "Cleaning up leaked objects" toda vez que for salvar.**

**Se recorrer ao SendMessage, tenha certeza de verificar quando um script está ativado dentro da da função, ja que mesmo scripts desativados recebem mensagens.**

##Depurando##

**Quando estiver depurando o código, o método Debug.Break() é extremamente útil para pausar o jogo nos quadros principais.**

##Reduzindo o Uso da Memória##

**Evite o uso de foreach()**. Este chama o getEnumerator() em seu tipo de lista, que vai alocar um enumerador na pilha apenas para jogar fora. Você deve usar a sintaxe mais detalhada C++-Style do for().

**Evite strings.** Strings são imutavéis no .NET e alocadas na memória. Você não pode as manipular como na linguagem C. Para UI's, use o [StringBuilder](https://msdn.microsoft.com/en-us/library/2839d5h5%28v=vs.71%29.aspx) para construir strings de uma maneira mais eficiente. Atrase a conversão para string até o mais tarde possível. Você pode usá-las como chaves, por que os literais devem apontar para a mesma instância na memória, mas não as manipule muito.

**Use structs.** tipos Struct in mono são alocados na pilha, então se tiver um classe utilitária que não vá sair do escopo, transforme em um struct. Lembre-se, structs são passadas por valor, então você deve prefixar um paramêtro com "ref" para evitar perdas na cópia.

**Substitua arrays fixos limitados ao escopo por structs.** Se você tem um array de tamanho fixo que não vá sair do escopo considere substituí-lo por um membro do array que você possa reutilizar, ou crie uma struct com campos que espelhem o array. Eu substitui um Vector3[4] que era alocado toda vez que chamava a classe Spine com uma ControlList struct que tinha quatro campos. e então eu adicionei uma propriedade "this[]" para acesso baseado no indice. Isto salvou uma tonelada de alocações, por que tinha uma frequência alta de funções.

**Evite os métodos de extensão do IEnumerable.** Nem precisa dizer que a maioria dos métodos de extensão do Linq IEnumerable, mesmo sendo úteis, vão criar novas alocações. Entretanto, eu fiquei surpreso que chamando .Any() em um IList(), que eu esperava ser uma função virtual para Count > 0, chamou uma alocação. A mesma coisa para outros métodos que deveriam ser triviais em um IList, como o First() e Last(). Se alguém puder me esclarecer o porquê disto eu agradeço. Por causa disso, e a restrição do foreach(), eu vou mais longe e digo evite abstrair o IEnumerable<> nas suas interfaces, e use o IList() em vez disso.

**Minimize o uso de ponteiros de funções.** Colocar um método de uma classe em um delegate ou um Func<> faz que seja guardada, o que aciona uma alocação. eu não sei nenhuma maneira de salvar uma ligação de um metodo sem guardá-lo. Eu deixei boa parte dos meus ponteiros de funções, por que eles são uma benção para a dissociação e eu vou ter que iver com as alocações, mas eu removi alguns.

**Cuidado com materiais clonados.** Se você tiver materiais de propridade de qualquer renderizador, o material será clonado mesmo se você não configurar nada nele. Este material não é GC'zado, e apenas será limpado quando mudar de level ou chamar Resources.UnloadUnusedAssets(). use o myRenderer.sharedMaterial se você não quiser ajustar esse material.


## Pegadinhas interessantes do sistema de serialização que não sei aonde mais colocar

Do blog da Unity:

### Classes personalizadas se comportam  como structs

    [Serializable]
    class Animal
    {
        public string name;
    }
    
    class MyScript : MonoBehaviour
    {
        public Animal[] animals;
    }

Se você criar um array de Animais com três referências para um único objeto `Animal`, são três objetos para o stream de serialização. Quando for desserializado haverão 3 objetos diferentes. Se for necessário serializar um grafo complexo com referências, não se deve confiar que o serializador do Unity vá resolver tudo automagicamente para você, será necessário um pouco de trabalho para conseguir que o grafo de objetos seja serializado corretamente. Veja o exemplo abaixo de como serializar as coisas que o Unity não serializa sozinho.

Note que isto só acontece com classes personalizadas. Como os dados desta classe são parte dos dados do `MonoBehaviour` em que eles são utilizados, eles são serializados "inline". Quando os campos fazem referência a um objeto que deriva de `UnityEngine.Object`, como em "`public Camera myCamera`", os dados dessa câmera não são serializados inline mas sim uma referência a este `UnityEngine.Object` é serializado.

### Não há suporte para null em classes personalizadas

Perguntinha rápida: Quantas alocações são feitas quando um objeto que use o script abaixo é desserializado?

    class Test : MonoBehaviour
    {
        public Trouble t;
    }
    
    [Serializable]
    class Trouble
    {
        public Trouble t1;
        public Trouble t2;
        public Trouble t3;
    }

Não seria estranho esperar uma única alocação, do objeto `Test`. Também não seria estranho esperar que sejam 2 alocações, uma para o objeto `Test` e uma para um objeto `Trouble`. Mas a resporta correta é **729**. O serializador não suporta `null`. Se um objeto é serializado e um campo for nulo, um objeto novo deste tipo é instanciado e serializado. Obviamente isto pode levar a ciclos infinitos, então há um limite de profundidade relativamente mágico de 7 níveis. Quando chega a este nível, param de ser serializados campos que possuem classes personalizadas, structs, listas e arrays. [1]

Como muitos dos subsistemas são construídos sobre o sistema de serialização, esta alocação inesperadamente grande para a classe `Test` irá fazer com que todos estes outros subsistemas ficarem mais lentos que o necessário. Quase sempre que investigamos os problemas de performance de nossos clientes nós encontramos este problema, tanto que adicionamos um alerta para este caso no Unity 4.5.

[1] Mentira, a resposta correta não é 729. Nos dias muito antigos antes deste limite de 7 níveis de profundidade, Unity entraria num loop infinito e acabaria com toda a memória se houvesse uma classe como a `Trouble`. A primeira correção para isto foi 5 anos atrás para que não fossem serializados campos que fossem do mesmo tipo da classe atual. Obviamente, isto não é a correção mais robusta, é fácil criar um ciclo usando `Trouble1 -> Trouble2 -> Trouble1 -> Trouble2`. Então pouco tempo depois foi implementado o limite de 7 níveis de profundidade para contemplar estes casos também. Mas o que importa é saber que se houver um ciclo, você terá problemas.

### Não há suporte a polimorfismo

Se você tiver o seguinte array

    public Animal[] animals

e preenchê-lo com uma instância de um cachorro, um gato e uma girafa, depois da serialização, haverão somente três instâncias de Animal.

Uma maneira de lidar com estas limitação é saber que se aplica somente a classes personalizadas, que são serializadas inline. Referências para outros objetos `UnityEngine.Object` são serializados como referências reais e para estas classes o polimorfismo realmente funciona. Assim basta derivar suas classes de `ScriptableObject` ou outra classe derivada de `MonoBehaviour`. O lado ruim disto é que será necessário guardar este objeto em algum lugar e não pode ser serializado inline corretamente.

Fontes:

http://devmag.org.za/2012/07/12/50-tips-for-working-with-unity-best-practices/

https://docs.google.com/document/d/1qrAcSyLoiVBNzOiJYlC64UiU3ZwDbsw-zSzIeRzZnnE/edit

http://docs.unity3d.com/Documentation/ScriptReference/index.Performance_Optimization.html

http://andrewfray.wordpress.com/2013/02/04/reducing-memory-usage-in-unity-c-and-netmono/

http://blogs.unity3d.com/2014/06/24/serialization-in-unity/