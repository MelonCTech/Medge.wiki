<p align="center"><img src="https://github.com/Water-Melon/Medge/blob/master/.misc/logo.png?raw=true" width="160px"/></p>
<p align="center"><img src="https://img.shields.io/github/license/Water-Melon/Melang" /></p>

# Purpose
One purpose to develop Medge is to verify the usability of the scripting language Melang. And the other purpose is to implement such an HTTP server that will be like a hybrid of openresty and PHP.

It integrates the request processing in scripting language and server implementation in C into one program. And for each request, it has a completely isolated script running environment.

# Features

- Processing request in scripting language

- Isolated script running environment

- An infinite loop will not cause the program to block other request processing

# Limitations

- Only support HTTP 1.x

- Only support HTTP short link

- Not support chunk mode
