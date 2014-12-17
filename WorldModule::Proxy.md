# WorldModule::Proxy

The proxy module manages instances of [the spriteCloud proxy](https://github.com/spriteCloud/proxy), which supports - amongst other things - HAR file capture and a few other useful features for testing.

Primarily it exposes these functions:

- `has_proxy?` returns true if there is a proxy instance up and running.
- `proxy` returns a client object for interacting with the proxy instance.

The functionality is also used by the [[browser|WorldModule::Browser]] module for automatically using the proxy instance if it exists.

# Configuration

The main configuration options for the proxy module are:
- `proxy.ip` - IP address or host of the proxy server
- `proxy.port` - port of the proxy server
- `proxy.spritecloud` - boolean flag for letting the module know that the proxy running at the IP:port combination is indeed the spriteCloud proxy.