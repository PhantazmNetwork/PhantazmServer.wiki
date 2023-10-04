This page is meant to serve as a high-level description of the **Scene API**, which is used to create custom minigames and lobbies.

# Scene API

All scenes, at minimum, implement the `Scene` interface. Scenes at their core are just containers of players that can be "shut down", upon which their players are removed (possibly sent to another scene, or kicked from the server).

Scene implementations are maintained by `SceneManager`, through which nearly all operations related to scenes must be performed. There is only one `SceneManager` instance, which can be obtained using the following code snippet:
```java
SceneManager manager = SceneManager.Global.instance();
```
Consult `SceneManager`'s javadoc to see what methods it has and how they must be used.

# PlayerView
Critical to the understanding of the Scene API is the `PlayerView`. A `PlayerView` is a representation of a specific `Player` — a Minestom class — who may or may not be online. One can convert a `PlayerView` into a `Player` using its `getPlayer` method, which returns an Optional which will be *empty* if the player is offline. `PlayerView` instances can be stored long-term, and can be obtained from a `PlayerViewProvider`.

As with `SceneManager`, there is only one instance of `PlayerViewProvider`.

```java
PlayerViewProvider provider = PlayerViewProvider.Global.instance();

//get a PlayerView from a UUID
PlayerView player = provider.fromUUID(UUID.randomUUID());

Optional<Player> playerOptional = player.getPlayer();
if (playerOptional.isPresent()) {
    Player player = playerOptional.get();
    
    //operations can now be performed on 'player'
    player.teleport(new Vec(0, 0, 0)).join();
}
```