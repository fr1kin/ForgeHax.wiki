Misc > **MatrixNotifications** sends out queue position notifications via [Riot/Matrix](https://about.riot.im/).

`.matrixnotifications enabled <0/1>`

`.matrixnotifications url <url>` - URL to the Matrix web hook

`.matrixnotifications user <name>` - user to ping for high priority messages

`.matrixnotifications skin-server-url <url>` - URL to the skin server. If left empty then no image will be used. (Default: `https://visage.surgeplay.com/face/160/`)

`.matrixnotifications queue-notify-pos <num>` - Position to start sending notifications at. (Default: `5`)

`.matrixnotifications on-connected <0/1>` - Message once connected to server (Default: `1`)

`.matrixnotifications on-disconnected <0/1>` - Message once disconnected from server (Default: `1`)

`.matrixnotifications queue-move <0/1>` - Message when player moves in the queue (Default: `1`)
