The user Join/Leave logging is one of the thing which is most like in **Gearz** by its users.
And also people find it difficult at times (_Even though its not that difficult after reading command help properly_)

**`NOTE:`** `I have used the default prefix `**_`?`_**` in the example below, but if you have changed the prefix for your guild, you will have to use that prefix instead.`

If you are fond of `welcome Image` You can simply run the command `?welcome [#channelName]`.
Lets say you have a channel named `#userLogs` and you want to enable welcome/goodbye images in that channel then you simply goto that channel and run `?welcome`.
But if you dont want the bot to type something in that channel, you can goto any channel and do `?welcome #userLogs`.

And then the bot will start sending Images _`only`_ when any new user joins the server or an old user leaves the server.
But if you are rather interested in displaying `text` only or rather both `image` and `text` then you will have to use the `setting` command manually.

If you dont know to use the setting command then you should have a look [here first](https://github.com/TheDiscordians/Gearz/wiki/Customizing-settings). Only then you should proceede.

If you read and understood the working of `setting command` then you can simpy do these commands are per your need to get the desired result with user Join/Leave logs.
1. **?setting edit logChannel #channel-name**
2. **?setting edit userJoinLog [true/false]** `NOTE: Don't include the []`
3. **?setting edit userLeaveLog [true/false]** `NOTE: Don't include the []`
4. **?setting edit welcomeMessage Welcome {user} to the {server} and so on... Everything here will be displayed.** 
5. **?setting edit farewellMessage Bye Bye {user}... Everything you keep on typing will be displayed as well.**
6. **?setting edit showGreetingText [true/false]** `Either to display the welcome and goodbye texts or not.`
7. **?setting edit showGreetingImage [true/false]** `Either to display the welcome and goodbye images or not.`
8. **?setting edit greetingImageID validID** `The image type to be displayed`


## Understanding the text and image combo.
- Lets say you want to display only the text when a user joins/leaves the server, then you run the commands `1, 2, 3, 4, 5 and 6`
`NOTE:` **`2`**`, and `**`3`**` depending on whether you want to display when user Joins, user Leaves or both.`
- Lets say you want to display on the image when a user joins/leaves the server, then you run the commands `1, 2, 3, 7 and 8` or simply use the welcome command as described earlier at the top.
- But if you want both the image and text you run all the commands accordingly. And the bot will send an Image with the texts in `welcomeMessage/farewellMessage` when the user joins/leaves.

## welcomeMessage / farewellMessage using templates.
It is possible for you to either mention a user, or simply display the name or the user tag (`i.e. username#0123`), and even the server name.
For that you simply have to use the following templates when you edit the welcomeMessage or farewellMessage.

- **{user}** `Will mention the user.`
- **{user:name}** `Will display the name of the user.`
- **{user:tag}** `Will display the tag of the user. i.e. username#0001`
- **{server}** `Will display the name of the server.`

`NOTE: These tempates are case insensitive and you can use them anywhere in your welcome/facewell message but if you type anything else that the ones listed above, it wont work.`

## Available greeting Images.
You are able to customize the welcome image that **Gearz** displays with something custom.
`greetingImageID` is the setting key which determines which image is to be used. Initially its valud is set to `default`. And you can customize it to anything available.

More information about this topic is available here ---> [CLICK ME](https://github.com/TheDiscordians/Gearz/wiki/Join-Leave-Images)