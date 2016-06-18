# IDE Setup

## Maven Repositories

All dependencies are deployed at central mavens and will be downloaded without any specific configuration.
In case you want to build a bcozy snapshot release and this release depends on further snapshot releases you have to add the following public repository to you global maven setting file.

`<?xml version="1.0"?>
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

</settings>`


