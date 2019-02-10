If we want to use some configuration from properties file we have created **project.properties**

Sample syntax to use the same.
In your Java Class file we can declare following code
`
@Value("${alexa.intent.name}")
	private String alexaIntentName;
`