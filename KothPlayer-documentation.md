Welcome to the KothPlayer documentation!
Here, you can learn how to allow other player classes to generate KothPlayer::class player data, and how it works.
This API is for developers only, and shouldn’t be used out of precaution. 

### KothPlayer config options
Now, there’s a config option which is called “player-creation”. This may be detailed in the config.yml file, but not detailed enough.
Setting player-creation to true will allow you to generate player data from the koth plugin its self. However, if you turn this off, you may outcome some errors, such as:
“Please use this command in-game”, when you’re already in-game.

This is how you can generate the koth player data from other player data plugins
We’ll use TestPlayer class as an example.

If a player data plugin is already created, you might want to go to the Player data::class which extends Player, and instead extends kothPlayer, like so:
```php
use koth\KothPlayer;
```

Once you’ve done that, you might want to rename this from:
```php
class TestPlayer extends Player){
```
to
```php
class TestPlayer extends KothPlayer){
```

If you haven’t yet created the plugin from other player data’s, then you can use the following:
Firstly, you’ll have to import the Player creation event.
```php
use pocketmine\event\player\PlayerCreationEvent;
```

Then, you can use:

```php
public function onPlayerCreation(PlayerCreationEvent $event){
	$event->setPlayerClass(TestPlayer::class);
}
```

This will allow you to set the player class as TestPlayer, which will extends KothPlayer, and kothPlayer will extend Player::class.

Once you’ve set that, you can create a new php class called “TestPlayer”, since that’s the example we’ll be using.
When created, you can now create the class and its codes, like so:

```php
use koth\KothPlayer;

class TestPlayer extends KothPlayer){
```
## Note you don’t have to put much into it if you don’t want to, since KothPlayer is generating the Koth related things. You can add more into it if you want to, but this is just an simple example that allows you to support KothPlayer class using another player class, which extends KothPlayer. You can make as much use as you want to with this, implement more functions, whatever. The choices are endless with this. But make sure not to re-add Koth related functions that are already in the KothPlayer::class, since that could cause issues to the plugin.
If you have any issues with this, please let us know by opening an issue. Thank you!