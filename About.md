## Welcome to the Ignite wiki!

> This page explains why I made Ignite and its concepts.

Ignite (or ignite.js) is a simple framework for discord.js designed to make bot development elegant and easy. I created this due to the frustrations I faced with other frameworks such as Sapphire, which I feel overcomplicate things, often by duplicating functionality which is already present in discord.js. They deviate from the thing I actually want to them to achieve, which is not having to worry about command registration and having an easy way to split up commands and event listeners into their own files. This is in part due to the fact that they were originally designed for use with prefix commands, and have not been redesigned with all the unnecessary boilerplate etc. that is required for prefix commands to work.

To help achieve this, Ignite only supports application commands, and I will continue to add support for new native Discord bot input features as they come out.

Ignite is based around _components_. These are classes that perform various functions, can be placed anywhere and can be loaded either automatically or manually, and hot-reloaded or removed while the bot is running. There are currently components for all types of application commands and a component to listen to events. Here's an example of a slash command:
```ts
export default new SlashCommandComponent(
  new SlashCommandBuilder()
    .setName("hello-world")
    .setDescription("Replies with 'Hello world!'"),

  async (interaction) => {
    await interaction.reply("Hello world!");
  }
);
```

Easy, right? Ignite doesn't do anything fancy here because it doesn't need to. Instead of faffing around with custom builders and arguments, it simply builds on what discord.js already provides.

The rest of this wiki has a complete guide and reference on all of Ignite's features.