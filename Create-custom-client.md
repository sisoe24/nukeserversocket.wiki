From the client point of view, the code can be sent either inside a **stringified** associative array or inside a simple string, with the latter being valid only when sending Python code.

The associative array should have the following keys: `text` and an optional `file`.

- `text`: Must contain the code to be executed as a string.
- `file`: Could contain the file path of the script that is being executed.

Although the associative array is optional when executing Python code, it is a requirement when executing BlinkScript. The key **file** must contain a valid file extension: `.cpp` or `.blink`.

> When sending a stringified array, the plugin will try to deserialize it with `json.loads()`.

## Port & Host address

NukeServerSocket by default will listen to any host address.

When connecting locally (same computer) you can specify the local host address (eg.`127.0.0.1`) in your socket client code. When connecting from a different computer you also specify the exact IP Address (eg `192.168.1.10`).

The port value is written to _.nuke/NukeServerSocket.ini_ inside the `server/port` field. Each time the user changes it, it gets update automatically. If used locally, this can be used from your extension to pick at which port to connect.

This is pretty much all you need to start your own extension for your favorite text editor or any other method you prefer.

If you still have some problems, please feel free to reach out for any questions.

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