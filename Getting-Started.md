# Set up your gradle Architectury project

## Repositories
### GroovyDLS
```gradle
repositories {
    maven {
        url = "https://api.modrinth.com/maven"
    }
}
```
### KotlinDLS
```gradle
repositories {
    maven(url = "https://api.modrinth.com/maven")
}
```