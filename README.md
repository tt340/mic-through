# mic-through

A minimal single-page web app that routes your microphone input directly to an audio output device (e.g. a Bluetooth speaker) using the Web Audio API.

**Live:** https://tt340.github.io/mic-through/

## Usage

1. Open the page on your device
2. Tap **Start** and grant microphone permission
3. Speak — audio is routed to your output device in real time
4. Adjust the volume slider as needed
5. Tap **Stop** to end the session

On Chrome/Android an output device selector appears, letting you choose a specific speaker or Bluetooth device. On other browsers the system's current audio output is used automatically.

## Notes

- **Feedback warning:** Using the built-in microphone and speaker simultaneously will cause a feedback loop. Use headphones or a Bluetooth speaker to avoid this.
- **HTTPS required:** `getUserMedia` is blocked on plain HTTP. The live URL above is HTTPS. For local testing, serve via `localhost`.
- **No dependencies:** plain HTML + JS, no build step.

## Local development

```sh
git clone https://github.com/tt340/mic-through.git
cd mic-through
python3 -m http.server 8080
# open http://localhost:8080
```

For testing on a phone over LAN, a self-signed HTTPS server is needed (see [HTTPS on LAN](#https-on-lan)).

### HTTPS on LAN

```sh
# Generate a self-signed cert (one-time)
openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 30 -nodes -subj '/CN=<your-laptop-ip>'

# Start HTTPS server
python3 -c "
import ssl, http.server
ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ctx.load_cert_chain('cert.pem', 'key.pem')
srv = http.server.HTTPServer(('0.0.0.0', 4443), http.server.SimpleHTTPRequestHandler)
srv.socket = ctx.wrap_socket(srv.socket, server_side=True)
print('Serving on https://<your-laptop-ip>:4443')
srv.serve_forever()
"
```

Open `https://<your-laptop-ip>:4443` on your phone and accept the certificate warning.
