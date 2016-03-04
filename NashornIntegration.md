The Nashorn module is used to run JavaScript on the server side by posting a script to an ResourceReference which is intended to execute it. 

Before the script is actually executed it is translated into an AST (Abstract Syntax Tree) and abort statements are injected to prevent the script to run endless. If the script hits the maximum run duration the thread which executes it is going to be interrupted and all loops and function calls are going to be skipped. 

Another feature is that you are able to monitor the actual allocated bytes of the thread which runs the script and abort the process if a given amount of memory is exceeded.

Setup
-----
WebApplication
```java
public class NashornApplication extends WebApplication
{

	private static NashornObject nashornObject = new NashornObject();

	@Override
	public Class<? extends Page> getHomePage()
	{
		return NashornPage.class;
	}

	@Override
	protected void init()
	{
		// 31457280 => 30mb
		mountResource("/nashorn", new NashornResourceReference("nashorn", 10, 5, TimeUnit.SECONDS,
			10, TimeUnit.MILLISECONDS, 31457280)
		{

			private static final long serialVersionUID = 1L;

			@Override
			protected void setup(Attributes attributes, Bindings bindings)
			{
				bindings.put("nashornObject", nashornObject); // which objects are going to be accessable
			}

			@Override
			protected Writer getWriter()
			{
				return new BufferedWriter(new OutputStreamWriter(System.out)); // Where to write output
			}

			@Override
			protected Writer getErrorWriter()
			{
				return new BufferedWriter(new OutputStreamWriter(System.out)); // Where to write errors
			}

			@Override
			protected boolean isDebug()
			{
				return true; // Outputs AST information and other stuff while executing the actual script
			}

			protected ClassFilter getClassFilter()
			{
				// default is to allow nothing!
				return new ClassFilter()
				{
					@Override
					public boolean exposeToScripts(String name)
					{
						return false; // which classes are allowed to be accessed (name is full qualified)
					}
				};
			}

		});
	}
}
```