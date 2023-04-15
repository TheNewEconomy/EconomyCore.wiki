# TNE API

TNE provides an internal API in addition to Vault support. This page deals only with the TNE API. If you're looking for the Vault API, you'll have to go to their page found [here](https://github.com/MilkBowl/VaultAPI/blob/master/README.md).

## Library
To use the TNEAPI, you'll have to add the TNE Core as a dependency to your project. Don't worry though the core doesn't have any implementation-specific code.

### Maven
```yaml
<repository>
    <id>codemc-releases</id>
    <url>https://repo.codemc.io/repository/maven-public/</url>
</repository>

<dependency>
    <groupId>net.tnemc</groupId>
    <artifactId>TNE</artifactId>
    <version>0.1.2.0-PRE-1</version>
    <scope>provided</scope>
</dependency>
```

## Get API Class

To get the TNE API after you've added TNE as a library into your project, you may simply use the API method in the TNECore class.
```java
import net.tnemc.core.api.TNEAPI;

TNEAPI api = TNECore.api();
```

## Events
TNE will have some custom events to add even more extendability options.

_Coming Soon_

## Module System
If you're looking for documentation-related to making a custom module for TNE, check out the module page.