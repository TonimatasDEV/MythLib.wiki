# Set up your gradle Architectury project

## Repositories
#### GroovyDLS
```gradle
repositories {
    maven {
        url = "..."
    }
}
```
#### KotlinDLS
```gradle
repositories {
    maven(url = "...")
}
```

## Dependencies
### Common
#### GroovyDLS
```gradle
...
```
#### KotlinDLS
```
dependencies {
    modApi("dev.tonimatas:mythlib-common:VERSION")
}
```
### Fabric
#### GroovyDLS
```gradle
...
```
#### KotlinDLS
```
dependencies {
    modApi("dev.tonimatas:mythlib-fabric:VERSION")
}
```
### Forge
#### GroovyDLS
```gradle
...
```
#### KotlinDLS
```
dependencies {
    modApi("dev.tonimatas:mythlib-forge:VERSION")
}
```