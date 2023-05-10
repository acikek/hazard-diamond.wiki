Add the Modrinth repository to your `build.gradle`:

```gradle
repositories {
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
        content {
            includeGroup "maven.modrinth"
        }
    }
}
```

Then add the following to your dependencies:

```gradle
dependencies {
    modImplementation "maven.modrinth:hazard-diamond:${project.hazard_diamond_version}"
}
```

As *Hazard Diamond* adds content to the game, it is recommended to require users to download it separately from your project.

The latest version along with its ID [can be found here](https://modrinth.com/mod/hazard-diamond/versions).