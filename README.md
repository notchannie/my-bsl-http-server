# Building an HTTP Server Using Bonezegei Scripting Language

A simple HTTP server built from scratch using Bonezegei Scripting Language (BSL) and the BSL Socket Library.

## Features

- Listens for HTTP connections on port 8080.
- Serves a Home Page at `/`.
- Serves an About Page at `/about`.
- Returns HTTP 404 Not Found for unknown routes.
- Uses low-level socket operations to receive requests and send HTTP responses.

## Project Structure

The project contains the following files and folders:

- `.gitattributes` - GitHub language identification.
- `LICENSE` - MIT License.
- `README.md` - Project documentation.
- `lib/` - BSL Socket Library files.
- `src/http.bzg` - Main HTTP server implementation.
- `documentation/` - Screenshots of the server pages and terminal.

## Requirements

- Bonezegei Scripting Language (BSL)
- BSL Socket Library
- Linux environment or another supported Bonezegei platform

## Installation and Setup

1. Install Bonezegei Scripting Language.
2. Open the project directory in your terminal.
3. Install the Socket Library if it is not already available:

   bzg install socket

4. Make sure the Socket Library files are available in the lib/ directory.

## Running the Server

Run this command from the project root:

    bonezegei src/http.bzg

The server will start listening on port 8080.

## Testing the Routes

Open your browser and visit these addresses:

- http://localhost:8080/ - Home Page (HTTP 200 OK)
- http://localhost:8080/about - About Page (HTTP 200 OK)
- http://localhost:8080/contact - 404 Not Found

## Screenshots

### Home Page

![Home Page](documentation/home.png)

### About Page

![About Page](documentation/about.png)

### 404 Not Found

![404 Not Found](documentation/404.png)

### Server Running in Terminal

![Terminal](documentation/terminal.png)

## How It Works

The server uses the BSL Socket Library to create a socket, bind it to port 8080, and listen for incoming connections.

When a browser sends an HTTP request, the server reads the request and checks the requested path. It then generates the appropriate HTML response and sends it back to the client.

The server closes the client connection after sending the response and continues listening for new requests.

## License

This project is licensed under the MIT License. See the LICENSE file for details.
