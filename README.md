# apresentacao-bim2-2025b-DiogoDDSantos

### Executando os codigos 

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

- Polimorfismo
  ~~~java
  public void render(float delta) {}
  ~~~
  ~~~java
  public void dispose() {}
  ~~~
