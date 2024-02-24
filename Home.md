# Welcome to the FastSocket wiki!
---
Have you ever struggled with the complexity of setting up traditional socket connections in Python? 🤔💻 You're not alone! I know that configuring and managing socket connections can be quite a challenge. But what if I told you there's a solution that simplifies this whole process? 🚀

Introducing FastSocket! 🔥 A powerful library (Still in its infancy) designed to quickly create TCP and UDP servers and clients with multi-connection handling. With FastSocket, you no longer have to worry about the intricate implementation details. Its straightforward API allows you to configure and manage network connections in Python easily and efficiently.

Ready to streamline your network programming life? Discover FastSocket today and take your projects to the next level! 💡 Installing it is as simple as running "pip install FastSocket". You can find a usage example in the repo 😉
The FastSocket library is designed to quickly create TCP and UDP servers and clients with multi-connection handling. The library provides a simple API for setting up and managing network socket connections in Python.

# First Step
## Server Example:
```python
from FastSocket.FastSocket import FastSocketServer, SockerConfig, Queue
import os

PUB_KEY_PATH: str = os.path.join(os.getcwd(), 'keys', 'pub_key.pem')
PRIV_KEY_PATH: str = os.path.join(os.getcwd(), 'keys', 'priv_key.pem') 

def print_msg(messages: Queue):
    while not messages.empty():
        msg, _ = messages.get()
        server.send_msg_stream(msg)
        
if __name__ == '__main__':
    config = SockerConfig(host='192.168.0.104', port=8080)
    
    server = FastSocketServer(config, PUB_KEY_PATH, PRIV_KEY_PATH)
    
    server.on_new_message(print_msg)
    
    server.start()     
```