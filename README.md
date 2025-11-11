# apresentacao-bim2-2025b-DiogoDDSantos

### Executando os codigos 
![2025-11-10 23-42-31](https://github.com/user-attachments/assets/c0bc0dcf-86d7-48b4-b4f7-cc828f1ced18)


### Questões
- Como são criadas as gotas em posições aleatórias?
  ~~~java
  private void spawnRaindrop() {
		Rectangle raindrop = new Rectangle();
		raindrop.x = MathUtils.random(0, 800-64);
		raindrop.y = 480;
		raindrop.width = 64;
		raindrop.height = 64;
		raindrops.add(raindrop);
		lastDropTime = TimeUtils.nanoTime();
	}
  ~~~

Usa MathUtils.random() para posicionar aleatóriamente a gota na posição x, considerando o tamanho da gota(64px) para não sair da tela.

- Como é detectada a colisão balde-gota?
  ~~~java
  while (iter.hasNext()) {
    Rectangle raindrop = iter.next();
    raindrop.y -= 200 * Gdx.graphics.getDeltaTime();
    if (raindrop.y + raindrop.height < 0) 
      iter.remove();
    if (raindrop.overlaps(bucket)) {
      dropsGathered++;
      dropSound.play();
      iter.remove();
    }
  }
  ~~~
Ultiliza o metodo overlaps para verificar se a gota e o balde estão colidindo.

### Exemplos
- Construtores
  ~~~java
 	public GameScreen(final Drop passed_game) {
		game = passed_game; 
		
		// Load images, 64px each
		dropImage = new Texture(Gdx.files.internal("droplet.png"));
		bucketImage = new Texture(Gdx.files.internal("bucket.png"));
		
		// Load the drop sfx and the rain background music
		dropSound = Gdx.audio.newSound(Gdx.files.internal("drop.wav"));
		rainMusic = Gdx.audio.newMusic(Gdx.files.internal("rain.mp3"));
      /
      .
      .
      .
      /
		// Init the camera objects.
		camera = new OrthographicCamera();
		camera.setToOrtho(false, 800, 480);
		touchPos = new Vector3();
		
		batch = new SpriteBatch();
		
		bucket = new Rectangle();
      /
      .
      .
      .
      /
		// Create Raindrops and spawn the first one.
		raindrops = new Array<Rectangle>();
		spawnRaindrop();
	}
  ~~~
O construtor GameScreen inicializa toda a tela do jogo: carrega imagens, sons, e cria os objetos iniciais como balde e a primeira gota.
  
- Criação de objetos
  ~~~java
    private void createDroplet() {
        float dropWidth = 1;
        float dropHeight = 1;
        float worldWidth = viewport.getWorldWidth();
        float worldHeight = viewport.getWorldHeight();

        Sprite dropSprite = new Sprite(dropTexture);
        dropSprite.setSize(dropWidth, dropHeight);
        dropSprite.setX(MathUtils.random(0f, worldWidth - dropWidth));
        dropSprite.setY(worldHeight);
        dropSprites.add(dropSprite);
    }
  ~~~
Esse método encapsula toda a lógica de criação, gerando gotas com posicionamento aleatório que respeita os limites da tela.

- Chamadas de métodos
  ~~~java
    public void render() {
        if (!clickedSplash) splashRender();
        else {
            input();
            logic();
            draw();
        }
    }
  ~~~
Nesse exemplo é possivel ver a função render() chamar outros métodos para a construção do jogo.
  
- Herança
  ~~~java
  public class Drop extends Game {}
  ~~~
  
  ~~~java
  public class MainMenuScreen implements Screen {}
  ~~~
  
  ~~~java
  public class GameScreen implements Screen {}
  ~~~

No exemplo do extends, podemos ver que a classe Drop herda todas as funcionalidades da classe Game, já nos casos de implementes temos um outro tipo de herança que oferece umas extenção aos métodos de outra classe. 

- Polimorfismo
  ~~~java
  public void render(float delta) {}
  ~~~
  ~~~java
  public void dispose() {}
  ~~~
Estes métodos são polimórficos porque implementam a mesma interface de formas diferentes: o render() do GameScreen controla o jogo, enquanto outras telas implementariam comportamentos distintos para o mesmo método, cada um especializado em sua função específica.

### Considerações finais
# Considerações Finais

No geral, tive facilidade com o exercício, foi bom para revisar conceitos já vistos em aula. A prática fora de hora me fez perceber como as boas práticas para se usar no trabalho final da disciplina.

Um momento de aprendizado foi compreender a aplicação dos `implements`, um conceito que não havia visto anteriormente, mas acredito que tenha entendido de forma melhor o seu uso.

As principais dificuldades foram sobre o entendimento da classe main do primeiro exemplo, mas trouxe valiosos aprendizados sobre a base de um jogo. De resto, foi uma prática muito produtiva que consolidou conhecimentos e demonstrou a importância de seguir convenções e padrões estabelecidos no desenvolvimento de jogos com LibGDX.
  
