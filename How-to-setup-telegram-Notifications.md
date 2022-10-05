# Notifications
The other set of values are used by to sent notifications to Telegram channel of your choice. I use Apprise for this, all possible platform to send notifications to are described here [Apprise website](https://github.com/caronc/apprise)


The Telegram part is described [here](https://github.com/caronc/apprise/wiki/Notify_telegram#account-setup)


First you need to create a bot to get a bot_token

Open telegram and search for 'BotFather' start a conversation

Type: /newbot

Answer the questions it asks after doing this (which get the name of it, etc).

When you've completed step 2, you will be provided a bot_token that looks something like this: 123456789:alphanumeric_characters.

Type /start now in the same dialog box to enable and instantiate your brand new bot.

Fill in the notify-url like this:

notify-urls = [ "tgram://2097657222:AAFSebMCJF6rQ6l46n21280K8y59Mg6w13112w/"]
