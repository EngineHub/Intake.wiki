# Custom Parameter Types

This guide describes how you use custom parameter types when using `ParametricBuilder`.

For the code samples, the classes demonstrated are from Bukkit. `CommandSender` describes an actor that can execute commands (players, remote users, etc.). `Player` implements `CommandSender` and can be cast from `CommandSender`.

## Accepting a Player Argument

Let's say that you want users to be able to specify a player. For example, you might want to make an `/ignite player` command.

To achieve that, the command handler would need to take a `Player` argument:

```java
public class IgniteCommand {

    @Command(aliases = "ignite", desc = "Set a player on fire")
    public void ignite(Player player) {
        player.setFireTicks(40);
        player.sendMessage("You appear to be on fire.");
    }

}
```

However, the command framework doesn't know what `Player` is or how to instantiate one, so we have to create and register a `Binding`.

### Creating a Binding

While you could write a dedicated class to implement the `Binding` interface, you can use `BindingHelper` instead. With that helper class, you can annotate methods with `@BindingMatch`.

```java
public class PlayerBinding extends BindingHelper {

    @BindingMatch(type = Player.class, behavior = BindingBehavior.CONSUMES)
    public Player getPlayerInput(ArgumentStack context) throws ParameterException {
        String input = context.next(); // Get the next string from the argument stream

        Player player = Bukkit.getServer().getPlayer(input); // Read the next argument
        if (player == null) {
            throw new ParameterException("Sorry, I couldn't find a player named '" + input + "'.");
        } else {
            return player;
        }
    }

}
```

The `type=` parameter tells the framework what kind of object to match, and the `behavior=` tells the command framework that you will be consuming a parameter. 

***Note:*** Actually, `behavior=` may be currently optional because it was previously used to determine automatic completion of parameters. The goal was that if you used, for example, `Location target` in your command handler method, the user could type `/tp #ho<TAB>` and magically, the command framework could auto-complete the command to `/tp #home` (as an example). However, that feature was removed because it wasn't well tested and presented some problems. Still, you may want to define the behavior anyway.

Once you've created a binding, you have to register it:

```java
ParametricBuilder builder = /* create a builder */;
builder.addBinding(new PlayerBinding());
```

Once registered, the ignite command will work as intended.

### Works as a Flag

You can also use a player as a flag argument too, such as in `/ignite -b sk89q wizjany` (-b is a flag, which takes a value). Your command handler would have to look like this:

```java
public class IgniteCommand {

    @Command(aliases = "ignite", desc = "Set a player on fire")
    public void ignite(Player player, @Switch("b") Player blameItOn) {
        player.setFireTicks(40);
        if (blameItOn != null) {
            player.sendMessage("It looks like " + blameItOn + " set you on fire!");"
        } else {
            player.sendMessage("You appear to be on fire.");
        }
    }
 
}
```

Remember `context.next()` from the binding? Whether the argument was specified as a flag or not, you don't have to worry.

### Accepting a Contextual Value

Previously demonstrated were arguments that users would specify, but there may be contextual arguments that you may want access to, such as the current `CommandSender`.

Currently you can create a `CommandLocals` object and store values on it by key, which is made available to registered bindings. An example of creating a context object is demonstrated below, which has to be done right before dispatching a command.

```java
CommandLocals locals = new CommandLocals();
locals.put(CommandSender.class, sender);
```

Accessing the contextual value from a binding is easy:

```java
public class MyBinding extends BindingHelper {

    @BindingMatch(type = CommandSender.class, behavior = BindingBehavior.PROVIDES)
    public Player getCommandSender(ArgumentStack context) throws ParameterException {
        CommandSender sender = context.getContext().getLocals().get(CommandSender.class);
        if (sender == null) {
            throw new ParameterException("Uh oh! The sender of the command is not known. This is a problem with the plugin.");
        } else {
            return sender;
        }
    }

}
```

The example takes the `CommandSender` from the context and checks to make sure that a sender is defined, just in case.

In the sample, `behavior=PROVIDES` is used to declare that the binding does not consume arguments.

After that binding is registered, it becomes possible to do the following:

```java
public class IgniteCommand {

    @Command(aliases = "ignite", desc = "Set a player on fire")
    public void ignite(CommandSender sender, Player player) {
        player.setFireTicks(40);
        player.sendMessage("You appear to be on fire.");
        // Tell the command caller too
        sender.sendMessage(player.getName() + " was engulfed in flames.");
    }

}
```

## Custom Annotations

What if a command can only be called by players and you want to cast `CommandSender` to a `Player` object automatically? Since you also want `Player` to be a possible input argument (i.e. `/command player`), you don't want to replace the binding that was previously made for `Player`.

One solution is to make a custom annotation such as `@Sender`. The particular design of the annotation is not notable except that it has to be available at runtime. In order to make the command framework properly use this annotation, you have to write a binding for it as well:

```java
public class MyBinding extends BindingHelper {

    @BindingMatch(classifier = Sender.class, type = Player.class, behavior = BindingBehavior.PROVIDES)
    public Player getPlayerSender(ArgumentStack context, Sender sender) throws ParameterException {
        CommandSender sender = context.getContext().getLocals().get(CommandSender.class);
        if (sender == null) {
            throw new ParameterException("Uh oh! The sender of the command is not known. This is a problem with the plugin.");
        } else if (sender instanceof Player) {
            return (Player) sender;
        } else {
            throw new ParameterException("Sorry, this command can only be used by players!");
        }
    }

}
```

Once you have done that, it becomes possible to use `@Sender` to accept a `Player` sender:

```java
public class IgniteSelfCommand {
 
    @Command(aliases = "igniteme", desc = "Set yourself on fire")
    public void igniteMe(@Sender Player self) {
        self.setFireTicks(40);
        self.sendMessage("You might want to call the emergency services.");
    }
 
}
```

If a non-player attempts to call the command, then the error will be shown.