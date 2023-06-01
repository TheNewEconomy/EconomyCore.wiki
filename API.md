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
TNE doesn't use the normal event system that most other plugins utilize because it would require TNE to include a completely irrelevant, and overly engineered platform-agnostic event system. This is why TNE sticks to using a callback-style system based on the Function system in Java. The way this is accessed is different than your normal Bukkit events, but will also allow you to utilize the same event code for TNE on any platform.

### Add a callback consumer
In order to add a "consumer" to a callback, you'll have to access the TNE callback manager. This could be done through the callbacks() method in the TNEAPI class or through the main TNE class itself, TNECore.callbacks(). Before adding a callback, make sure you know which callback you want to implement first. You may find the various class [here](https://github.com/TheNewEconomy/EconomyCore/tree/main/Core/src/net/tnemc/core/api/callback).

```
//We will access the callback manager through the API class.
TNECore.api().callbacks().addConsumer("insert callback name", (callback)->{
      //TODO: add you code here.
      return false;
    });

```

In this example, you'll notice you need to specify the callback name as well as your function, which should take the callback class as an argument, and should return a boolean. The boolean which is returned should be based off of whether the callback should be cancelled or not. If you wish to cancel the action associated with the callback simply return true, otherwise false. TNE also has [an enum](https://github.com/TheNewEconomy/EconomyCore/blob/main/Core/src/net/tnemc/core/api/callback/TNECallbacks.java) which provides easy access to the names for every built-in callback.

### Add a new callback
If you wish to implement a new callback that other addons may utilize this is done using the Callback Manager too.

```
//You need to provide the name for your callback, as well as, your class associated with the callback.
TNECore.api().callbacks().addCallback("your_callback_name", YourCallbackClass.class);
    
//To call your custom callback simple provide the instance of your callback class object.
TNECore.api().callbacks().call(new YourCallbackClass());
```

## Module System
If you're looking for documentation-related to making a custom module for TNE, check out the module page.