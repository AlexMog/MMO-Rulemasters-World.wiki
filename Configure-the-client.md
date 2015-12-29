The client configuration is separated in two parts:

- The resources configurations
- The API configuration

We will take a look first on the API configuration, who is located directly in the code, in form of constants, in some classes.

Here are the classes who need an access to the API and has constants to the API that you will need to change (by default, they are linked to the default API):
- src/alexmog/rulemastersworld/frames/CrashcatchedFrame.java - This frame is opened when the game crashes. And will be used to send a report on an API system. The constant name is "REPORT_LINK".
- src/alexmog/rulemastersworld/scenes/LoginSceneWidget.java - On this scene is located the register page. You will need to search to the word "/register" to find it. Sorry, I forgot to add a constant.
- src/alexmog/rulemastersworld/util/HttpUtils.java - This class is an utility functions class. It is used to simplify http requests, and will help to get the servers list. The const is "GAMESERVERS_LINK".
- src/alexmog/rulemastersworld/util/LoginHelper.java - This class is a helper to the login system. It is used to log into the game, and get your login token. The const is "TOKEN_LINK".

You will need to create your own restful api system to use completly the client.

I will explain on another page how the API works, and what are the parametters for each calls.