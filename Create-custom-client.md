From the client's point of view, the code can be sent either inside a **stringified** associative array or inside a simple string, with the latter being valid only when sending Python code.

The associative array should have the following keys: `text` and an optional `file`.

- `text`: Must contain a string with the code to be executed.
- `file`: [Optional] It can be the file path of the running script.

Although the associative array is optional when executing Python code, it is mandatory when executing BlinkScript. The key **file** must contain a valid file extension: `.cpp` or `.blink`.

> When sending a stringified array, the plugin will try to deserialize it with `json.loads()`.

## Port & Host address

NukeServerSocket, by default, will listen to any host address and the specified port inside the plugin.

### Host
When connecting locally (same computer), you can specify the localhost address (e.g., `127.0.0.1`) in your socket client code. When connecting from a different computer, you specify the exact IP Address (e.g., `192.168.1.10`).

### Port
When the user changes the port from within the plugin, the value gets written automatically inside the `.nuke/NukeServerSocket.ini -> server/port` field. So if used locally, your extension can use it to pick the port address.

With this, you can start your extension for your favorite text editor or any other method you prefer.

If you still have some problems, please feel free to reach out with any questions.

## Code Sample

### Python

```py
"""Python Send data example."""
from __future__ import print_function

import os
import json
import socket
import configparser


def get_port():
    """Get Port configuration from .nuke/NukeServerSocket."""
    config = configparser.ConfigParser()
    config.read(os.path.join(
        os.path.expanduser('~'), '.nuke', 'NukeServerSocket.ini')
    )
    return config['server'].get('port', 54321)


s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# connection host and port must match information inside Nuke plugin
# 127.0.0.1 == localhost
s.connect(('127.0.0.1', get_port()))

data = "print('Hello World from py')"
# or
data = {
    "text": "print('Hello World from py')",
    "file" : "path/to/file.py" # optional
}

# if data is a simple string json.dumps is not required
data = json.dumps(data)

s.sendall(bytearray(data))

# the returned data from NukeServerSocket
data = s.recv(1024)

s.close()

print("Result :", data) # Hello World from py
```

### Node.js

```js
// Send Data Example node.js
import * as os from "os";
import * as path from "path";
import { Socket } from "net";
import * as loadIniFile from "read-ini-file"; // `read-ini-file` is an external module.


/**
 * Get the server port value from NukeServerSocket.ini
 */
function getPort() {
    const iniContent = loadIniFile.sync(
        path.join(os.homedir(), ".nuke", "NukeServerSocket.ini")
    );
    
    return iniContent["server"]["port"];
}

const socket = new Socket();

// connection host and port must match information inside Nuke plugin
socket.connect(getPort(), '127.0.0.1', function () {

    const data = {
        "text": "print('Hello World from node.js')",
    };

    // stringify the object before sending
    socket.write(JSON.stringify(data));
});

// the returned data from NukeServerSocket
socket.on('data', function (data) {
    // data could be <Buffer> | <string> | <any>
    console.log(data.toString('utf8'));
    socket.destroy();
});
```