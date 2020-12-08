#### Repository
```
repositories {
    maven { url "https://nexus.breadhub.co.uk/repository/maven-releases/" }
}
```

#### Dependency
```
dependencies {
    compile 'uk.co.breadhub:RandomBukkitUtils:1.1_b11'
}
```


#### Example build.gradle config

```
apply plugin: 'java'

repositories {
	jcenter()
	maven { url "https://nexus.breadhub.co.uk/repository/maven-releases/" }
}

configurations {
	external
}

dependencies {
        compile 'org.jetbrains:annotations:16.0.2'
	external 'uk.co.breadhub:RandomBukkitUtils:1.1_b8'
	configurations.compile.extendsFrom(configurations.external)
}

group = 'com.example'
version = '1.0.0.1_A1-SNAPSHOT'

sourceCompatibility = 1.8
targetCompatibility = 1.8

def root = project.projectDir.parentFile

sourceSets {
	main {
		java {
			srcDir new File(root, "src")
		}
		resources {
			srcDir new File(root, "resources")
		}
	}
}

jar {
	from sourceSets.main.output
	from {
		configurations.external.collect {
			it.isDirectory() ? it : zipTree(it)
		}
	}
}

processResources {
	inputs.property "version", project.version
	from(sourceSets.main.resources.srcDirs) {
		include 'plugin.yml'
		expand 'version': project.version
	}
	from(sourceSets.main.resources.srcDirs) {
		exclude 'plugin.yml'
	}
}
```