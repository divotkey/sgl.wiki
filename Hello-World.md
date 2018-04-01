The entry point of the Hello World application uses the graphics configuration `GfxConfigurator` utility class to create the application configuration structure. This structure along with an instance of an `ApplicationListener` is passed to the constructor of the Java2dApplication. This will engage the application. In most cases this is the only thing to be done within the main routine.

```Java
public class Lauchner {

	public static void main(String[] args) {
		new Java2dApplication(getConfig(), new HelloWorld());
	}
	
	private static Java2dApplicationConfig getConfig() {
		GfxConfigurator gfxc = new GfxConfigurator();
		gfxc.runDialog();
		
		return Java2dApplicationConfig.create(gfxc);
	}

}
```

The actual application is realized in the `HelloWorld` class which must implement the `ApplicationListener` interface. The class simply writes the text "Hello, World!" at the center of the screen.

Notice that within the update method the `beginUpdate()` and `endUpdate()` of the SGL graphics module is called. This is required in order to switch the back and front buffer and to pump events through the application. Without this, the application would not react on the window close button for example.

```Java
public class HelloWorld implements ApplicationListener {
	
	@Override
	public void create() {
		// intentionally left empty
	}

	@Override
	public void dispose() {
		// intentionally left empty
	}

	@Override
	public void update(double dt) {
		Graphics2D g = Sgl.graphics.beginUpdate();
		g.setColor(Color.WHITE);
		float x = Sgl.graphics.getWidth() / 2;
		float y = Sgl.graphics.getHeight() / 2;
		g.drawString("Hello, World!", x, y);
		Sgl.graphics.endUpdate();
	}

	@Override
	public void resize(int width, int height) {
		// intentionally left empty
	}

}
```