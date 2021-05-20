# Maven plugins

```xml
<plugin>
	<groupId>org.openapitools</groupId>
	<artifactId>openapi-generator-maven-plugin</artifactId>
	<version>4.3.1</version>
	<executions>
		<execution>
			<goals>
				<goal>generate</goal>
			</goals>
			<configuration>
				<inputSpec>${project.build.directory}/contracts/openapi.yaml
				</inputSpec>
				<language>java</language>
	
				<output>${project.build.directory}/generated-sources</output>
				<apiPackage>com.myapi.api</apiPackage>
				<invokerPackage>com.myapi.handler</invokerPackage>
				<modelPackage>com.myapi.model</modelPackage>
				<generateModels>true</generateModels>
				<generateModelTests>false</generateModelTests>
				<generateModelDocumentation>false</generateModelDocumentation>
				<generateSupportingFiles>true</generateSupportingFiles>
				<generateApis>true</generateApis>
				<generateApiTests>false</generateApiTests>
				<configOptions>
					<!--
					For list of available libs check: https://openapi-generator.tech/docs/generators/java/
					-->
					<library>resttemplate</library>
					<dateLibrary>java8</dateLibrary>
				</configOptions>
			</configuration>
		</execution>
	</executions>
</plugin>
```