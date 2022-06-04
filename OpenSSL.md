**kameloso** uses [**OpenSSL**](https://www.openssl.org) to establish secure connections. It is the de facto standard SSL library in the Posix sphere (Linux, macOS, ...), but not so on Windows. If you run into errors about missing SSL libraries when attempting to connect on Windows, supply the `--get-openssl` flag to download and launch the installer for [**OpenSSL for Windows**](https://slproweb.com/products/Win32OpenSSL.html), and opt to install to Windows system directories when asked.

## Connecting

To connect to an SSL server it's generally enough to just connect to a standard SSL port, such as **6697** or **443**.

If you're connecting to an SSL server on a non-standard port and the autodetection doesn't work, simply pass `--ssl` to the program to force it, or persistently set `ssl` to `true` in the configuration file, under `[Connection]`.

## SSL certificate verification

While rare now, if you see errors about not being able to verify certificates, you may also need to supply a certificate bundle file. Pass `--get-cacert` to download and automatically enable the [`cacert.pem`](https://curl.se/ca/cacert.pem) file extracted from Mozilla Firefox by the cURL project.

## Why not use Windows' own Secure Channel SSL?

Ideally we would, but there are no ready D libraries wrappers for it.