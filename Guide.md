This section of the wiki is a comprehensive guide to Ignite's functions.
This is not an API reference.

# How Ignite works
Before we get started with your first bot using Ignite, let's take a look at how Ignite handles your logic and data for all your interactions and event handlers, and what the main client has to offer.

Ignite revolves around _plugins_. Originally these were to be called components, but this was changed to avoid confusion with Discord message components, so you may see references to them. A plugin is an instance of a class containing data specific to deploying the command or handling the event, and a function with the plugin's logic. A module (refers to a regular Node module) can contain several plugins.

Plugins are _registered_ to a PluginManager instance, which is a property on all IgniteClient instances. Plugins can be added to a PluginManager instance using any method you like - you can store them anywhere so long as they can be registered to the instance. The recommended method is to statically import them in your main file and add them to the instance using the addPlugins() method, which takes a rest parameter of plugins. However, a utility dynamicImport() function is provided to allow adding plugins on the go, which takes a path to import modules from. Once your plugins are imported, they can be safe enabled and disabled, removed completely, and retrieved at any point where you have access to the instance. The custom client is provided as an optional parameter that you can use in plugin functions, which includes access to the PluginManager instance.

It is important to not confuse the terms _register_ and _deploy_ when using Ignite. Registering refers to registering, i.e adding, a plugin to a PluginManager instance. Deploying refers to pushing application command data to Discord.