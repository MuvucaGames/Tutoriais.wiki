# Unity3D Best Practices #

Aqui seram descritas as melhores praticas para usar Unity 3D, que foram copiadas e adaptadas de alguns sites, na maioria de [Glen Stevens](http://www.glenstevens.ca/unity3d-best-practices/)

##Process##

**Cada membro do time deve manter uma segunda copia do projeto para testes** se o time estiver usando controle de versionamento(Git por exemplo). Quando mudanças forme realizadas no projeto, essa segunda copia(copia limpa) deve ser atualizada e testada. Ninguém deve fazer alterações nas suas copias limpas. Elas sao especialmente importantes quando se trata de verificar Assets que estão faltando.

##Organização da Scene##

**Game Object vazios(empty game objects) nomeados devem ser usados como pastas nas Scenes.** Scenes que são organizadas com cuidado facilitam a procura de Objects.



**Coloque os Prefabs e as pastas (Empty Gmae Object) nas coordenadas 0 0 0.** Se a Transform nao é especificamente usada no posicionalento de um Object, esse deve estar na origem (x= 0, y= 0, z= 0). Deste modo tende-se a ter menos perigo de encontrar problemas com posicionamento local e global, tornando o código mais simples.



**Coloque o chão do World na coordenada y = 0.** Isso facilitara na hora de colocar objetos no chão, e o World poderá ser tratado como 2D (quando apropriado) na logica, na inteligencia artificial e física do jogo.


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


**Coloque o pivot dos personagens e objetos que ficam de pé em suas bases, não nos seus centros.** Isso facilita na hora de colocar os objetos não chão com precisão. Também ajuda na logica de um jogo 3D, podendo ser tratado como um 2D, se possível.

**Crie todas as Meshes olhando para a mesma direção (eixo Z positivo ou negativo).** Isso se aplica para todas as Meshes que tenham o conceito de direção, por exemplo personagens. Muitos algorítimos serão simplificados se todos encararem a mesma direção originalmente.

**Use a escala certa desdo princípio.** Quando criar as artes, faca de forma com que elas possam ser diretamente importadas sem precisar modificar a escala (scale transform x=1, y=1, z=1).  Use o cubo padrão do Unity para fazer comparações de escala. Escolha uma razão entre a escala global para unidade do Unity, e guarde-a durante o resto do desenvolvimento.

**Faça um objeto plano** para usar com componentes GUI e particulas criadas manualmente. Faça o lado plano virado para o z-axis para facilitar o billboarding (colocar textura, imagem, etc) e a construção de uma GUI.

**Crie e use artes de teste**

- Marcas quadradas para os Skyboxes (Céu).
- Um grid.
- Varias cores lisas para teste de sombreamento: branco, preto, 50% cinza, vermelho, verde, azul, magenta, amarelo e ciano.
- Gradientes para teste de sombreamento: preto para branco, vermelho para verde, vermelho pra azul, verde pra azul.
- Quadriculado de branco e preto.
- Mapas suaves e acidentados.
- Equipamentos de iluminação (lighting rig) , como prefab, para configurar rapidamente as Scene de testes.


##(WIP)Prefabs##

**Use Prefabs para tudo.** Os únicos objetos na Scene que não são Prefabs devem ser pastas(Empty Game Object). Até mesmo objetos únicos que devem *ser usados somente uma vez* devem ser Prefabs. Isso facilita na hora de fazer modificações que não necessitam mudanças na Scenes.

##Time (Tempo)##

**Mantenha sua própria classe Time para realizar pausas mais facilmente.** Utilize Time.DeltaTime e Time.TimeSinceLevelLoad para 'contabilizar' pausas e TimeScale. Isto exigirá disciplina dos programadores, mas tornará as coisas mais fáceis e organizadas a longo prazo, especialmente quando executado de locais diferentes (Ex: animações de interfaces, e animações de jogo).

##Spawning Objects##

**Não deixe objetos 'Spawnados' quebrar sua hierarquia ao executar o jogo** Defina o objeto de cena como 'pai hierarquico' dele para ser mais fácil encontrá-lo quando o jogo está em execução. Este objeto pode ser vázio ou até mesmo um Singleton, para facilitar o acesso via código.

##Class Design##

**Utilize Singletons quando conveniente** A classe à seguir tornará como Singleton qualquer classe que a Herdar.

```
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
```

Singletons são úteis quando usados como gestores, tal como ParticleManager, AudioManager ou GUIManager.
(continua...)

##Texto##

**Se você tem muita história em texto, coloque-os em um arquivo**. Não coloque-os em um campo para edição no inspector. Faça que seja fácil de alterar sem a necessidade de abrir o editor do Unity, e especialmente sem que seja necessário salvar a Scene.

**Se você planeja traduzir, separe todas as string em um local.** Existem muitas formas de fazer isso. Uma maneira é definir um Text Class com um campo string público para cada string, com o padrão marcado como Inglês, por exemplo. Outras linguagens herdam essa classe e reescrevem os campos com suas próprias traduções equivalentes.

Técnicas mais sofisticadas (apropriada quando o campo de texto é muito grande e/ou o numero de linguagens é grande) vão ler uma planilha e entender qual é a string certa baseada na linguagem escolhida.

##Testando e Depurando##

**Faça seu próprio contador de FPS**. Sim. Ninguém sabe o que esse contador de FPS do Unity realmente mede, mas não é frame rate (frequência dos quadros). Implemente o seu próprio assim o número pode corresponder com a intuição e inspeção visual.

**Crie um jeito de mostrar a posição do jogador no Mundo**. Isso facilita a identificação de bugs que occorem em um lugar especifico do mundo, o que deixa mais fácil de depurar.

**Implemente opções de depuração para facilitar os teste**. Alguns exemplos:

* Desbloquear todos os items.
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