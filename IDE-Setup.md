# IDE Setup

## Dependency Management

Bcozy is using the maven toolchain. All dependencies are deployed at the central maven repositories and will be downloaded without any specific configuration for stable releases. In case you want to build a bcozy snapshot release and this release depends on further snapshots you have to add the following public repository configuration to you global maven setting file.

```xml
<?xml version="1.0"?>
<settings>
	<profiles>
	    <profile>
	        <id>openbase</id>
	        <properties>
				<downloadJavadocs>true</downloadJavadocs>
				<downloadSources>true</downloadSources>
			</properties>
	    </profile>
        <profile>
            <id>sonatype</id>
            <activation>
                <activeByDefault>false</activeByDefault>
            </activation>
            <repositories>
                <repository>
                    <id>sonatype-oss-public</id>
                    <url>https://oss.sonatype.org/content/groups/public/</url>
                    <releases>
                        <enabled>true</enabled>
                        <updatePolicy>interval:60</updatePolicy>
                    </releases>
                    <snapshots>
                        <enabled>true</enabled>
                        <updatePolicy>always</updatePolicy>
                    </snapshots>
                </repository>
            </repositories>
        </profile>		-->
	</profiles>
	<activeProfiles>
		<activeProfile>openbase</activeProfile>
	</activeProfiles>
</settings>
```