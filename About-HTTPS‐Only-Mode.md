## About

The HTTPS-Only Mode is a security feature in modern web browsers that enforces the use of HTTPS (HTTP over SSL/TLS) connections for all website traffic. The primary purpose of this mode is to enhance user privacy and security by ensuring that all web communications are encrypted and protected from eavesdropping or tampering by third parties.

However, Veadotube's WebSocket communication is intended for use within a local network, and therefore, it uses the insecure ws protocol instead of the secure wss protocol.
As a result, the remove-veadotube feature needs to open pages over HTTP in order to establish the WebSocket connection successfully.
Some mobile browsers may only allow HTTPS communication by default, which can prevent access to the remove-veadotube feature.
If you encounter issues accessing the feature, please refer to the following instructions to modify your browser settings.

## How to disable

1.  Open your mobile browser and go to the settings or preferences menu.
1. Look for a section related to privacy, security, or internet settings.
1. Find an option titled something like "HTTPS-Only Mode," "Always Use HTTPS," or something similar.
1. This setting is typically enabled by default to enhance security and privacy by forcing the browser to use HTTPS connections whenever possible.
1. Tap or click on this option to disable or turn off the HTTPS-Only Mode.
1. After disabling HTTPS-Only Mode, your mobile browser will no longer attempt to upgrade insecure HTTP connections to HTTPS automatically.
1. You may need to restart your browser or clear the cache and cookies for the changes to take effect fully.

It's important to note that disabling HTTPS-Only Mode can potentially expose your browsing activities to security risks, such as man-in-the-middle attacks or eavesdropping on unencrypted connections. 