This is a guide that tries to explain how to configure bridge to Frinode IRC sever step by step. Connecting to FreeNode bride is a bit tricky task, I hope this guide will help.

Main problem with FreeNode is that, some channels accept only registered users, and in order to bridge properly you should register two users. First you should register user, you will use for communication, and, second you need to register a user for you bridge bot. This is not quite obvious action. So let's go step by step.

## Initial setup and config example.

Let's imagine you have a your homeserver have beet set up at ```example.com``` domain and your user name is ```user```.

First you should follow the basic installation instructions, we will repeat here. Follow this (HOWTO)[https://github.com/matrix-org/matrix-appservice-irc/blob/master/HOWTO.md] using this server section sample as an inspiration.

```
  servers:
    chat.freenode.net:        ############## CHANGE THIS #############
      name: "FreeNode Server" ############## CHANGE THIS #############
      port: 6697
      ssl: true
      sslselfsign: false
      sasl: false
      sendConnectionMessages: true
      quitDebounce:
        enabled: false
        quitsPerSecond: 5
        delayMinMs: 3600000 # 1h
        delayMaxMs: 7200000 # 2h
      modePowerMap:
        o: 50
        v: 1
      botConfig:
        nick: "ExampleComBot"                                         ############## CHANGE THIS #############
        password: "erjlwerkjlkertjlwtwrketjrlewtjrlewtjrewterwterty"  ############## CHANGE THIS #############
        joinChannelsIfNoUsers: true
      privateMessages:
        enabled: true
        federate: true
      dynamicChannels:
        enabled: true
        createAlias: true
        published: true
        joinRule: public
        groupId: +myircnetwork:localhost
        federate: true
        aliasTemplate: "#_freenode_$CHANNEL"  ############## CHANGE THIS #############
      membershipLists:
        enabled: false
        floodDelayMs: 10000
        global:
          ircToMatrix:
            initial: false
            incremental: false
          matrixToIrc:
            initial: false
            incremental: false

          - room: "!fuasirouddJoxtwfge:localhost"
            matrixToIrc:
              initial: false
              incremental: false
        channels:
          - channel: "#foo"
            ircToMatrix:
              initial: false
              incremental: false
      mappings:
        "#thepub":
          roomIds: ["!kieouiJuedJoxtVdaG:localhost"]
      matrixClients:
        userTemplate: "@_freenode_$NICK" ############## CHANGE THIS #############
        displayName: "$NICK (IRC)"
        joinAttempts: -1
      ircClients:
        nickTemplate: "$DISPLAY[m]" 
        allowNickChanges: true
        maxClients: 30
        ipv6:
          only: false
        idleTimeout: 10800
        reconnectIntervalMs: 5000
        concurrentReconnectLimit: 50
        lineLimit: 3
```
Important lines are marked with ```CHANGE THIS``` sign. 

First you should set irc server host and give it some name. 

Then set up nick and password for your bridge bot. Nick for a bridge but should be unique, choose a name nobody will use but you. ```Bot``` suffix will be appreciated. But do not make nick too long, it's length is quite limited. We will register that nick later.

Then change ```aliasTemplate:``` and  ```userTemplate:```. Using a ```_freenode``` prefix is a kind of tradition. So you can just copy these lines to your config, if you do not want some custom names for bridged rooms and users.

## Registering a bot nick
Freenode has quite strict rules about registration. They do not allow nick being logged it twice, and they do not allow to register more then two nicks per e-mail. So it you have some nick already registered for your e-mail, you better to prepare a new e-mail for registering your bot.

So check, that your bridge is not running and not connected to irc using bot's nick, find some irc-chat program, and connect to freenode using your bot nick. Web chat https://webchat.freenode.net/ can be a good solution. Do not provide a password, since it is not registered yet, and connect to #freenode room.

Once we connected we will interact with ```NickServ``` bot using ``\msg``` command in order to register our bot nick. Issue a command 

```
/msg NickServ REGISTER YourPasswordFromConfigFile your-email@domain.tld
```
you will receive a private message from NickServ saying, about confirming your e-mail in order to complete the registration.

You will get a e-mail a verification code and instruction to send another command to NickServ bot:

```
/msg NickServ VERIFY REGISTER YourBridgeBotName veRiFicaTi0NcOde
```
After that log out from chat, so your bot nick was not in use, run back your bridge, and check that your log now has lines like these:
```
INFO:BridgedClient <YourBridgeBotName@chat.freenode.net#jf2sl5fzeuo00> Connecting to IRC server chat.freenode.net as YourBridgeBotName (user=matrixirc)
......
INFO:req onPrivateMessage: chat.freenode.net from=NickServ (null@chat.freenode.net) to=YourBridgeBotName (null@chat.freenode.net) action={"type":"notice","text":"This nickname is registered. Please choose a different 
INFO:req [9wqzev2ot8s00] [[I->M] ] Ignoring non-message PM
INFO:req onPrivateMessage: chat.freenode.net from=NickServ (null@chat.freenode.net) to=YourBridgeBotName (null@chat.freenode.net) action={"type":"notice","text":"You are now identified for \u0002YourBridgeBotName\u0002
`````
If you have this ```You are now identified for``` message there, then we managed successfully register and configure bridge bot. 

To be continued... 