# Contributing to Tilemap Town

I'm happy to accept help with Tilemap Town. You can request features or report bugs, and you can contribute code, graphics, and audio.

Your contribution must not contain any code, graphics, or audio that was created with generative AI. You may adapt art that you didn't create but have permission to use (such as art from [OpenGameArt](https://opengameart.org/)) but you must specify where they came from and who the artist was, and that art must not have been made with AI.

By contributing art, you are agreeing to allow me to distribute it as part of Tilemap Town. If you want to, you can license it in a way where it can be distributed as part of Tilemap Town but can't be reused for other projects without your permission.

If you would like to help out with [the wiki](https://wiki.novasquirrel.com/index.php?title=Tilemap_Town), you can ask for a wiki account.

## Code changes

You should probably reach out before making major changes, especially changes to the protocol, so we can make sure that it's a good fit for the project.

I would like to avoid adding more dependencies to the official web client or official server unless there's a pretty good reason for them. Adding imports for more modules from the Python standard library is fine.

Try to avoid using HTML/CSS/JavaScript features that were very recently added, or at least provide some sort of fallback.

## What Tilemap Town is

Tilemap Town is a virtual world that gives users a set of tools that aim to help facilitate human creativity, including pixel art, maps, and roleplaying. RPG elements and game mechanics should be in the form of user-created areas, instead of being built into Tilemap Town. Built-in behaviors (client-side and server-side) that are more generic and facilitate creativity are okay, for example additional kinds of gadgets or additional kinds of behaviors for when tiles are touched.

It should be easy to create a Tilemap Town client or bot, and additions to the protocol should be designed with progressive enhancement in mind. Think about what a user's experience would be like if their client doesn't support the feature you're thinking of adding, or if it only supported a simpler version of the feature. There should not be an assumption that the user is using the official web client, or a web client at all. Therefore, the server should not send HTML, CSS, or JavaScript code to the client, because that would be too much of a burden on developers making clients that are not web applications.

Privacy and consent are very important on Tilemap Town. You should be able to trust that a message you send or an activity you do will only be seen by people who were present when it happened, and you need to be able to clearly see everyone who will receive it. This is why Tilemap Town notifies users when an object may be listening to chat messages, or when someone enters the map you're on. Tilemap Town does not have server-side chat history by choice.
