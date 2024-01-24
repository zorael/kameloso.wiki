**kameloso** uses [**OpenSSL**](https://www.openssl.org) to establish secure connections. It is the de facto standard SSL library in the Posix sphere (Linux, macOS, ...), but not so on Windows.

If you run into errors about missing SSL libraries when attempting to connect on Windows, supply the `--get-openssl` flag to download and launch the installer for [**OpenSSL for Windows**](https://slproweb.com/products/Win32OpenSSL.html), and opt to install to Windows system directories when asked.

## Connecting

To connect to an SSL server it's generally enough to just connect to a standard SSL port, such as **6697** or **443**.

If you're connecting to an SSL server on a non-standard port and the autodetection doesn't work, simply pass `--ssl` to the program to force it, or persistently set `ssl` to `true` in the configuration file, under `[Connection]`.

### SSL certificate verification on Windows

The library we use to make secure connections does not have the ability to fetch certificates from Windows' own certificate storage, so in addition to a system-wide installation of OpenSSL, you will also need a certificate authority bundle file. If you pass `--get-cacert` on the command line, the program will download a [`cacert.pem`](https://curl.se/ca/cacert.pem) file as extracted from Mozilla Firefox by the cURL project, and save it next to your configuration file.

If you want to save it elsewhere, pass a path to `--cacert=` at the same time as `--get-cacert`. 

```sh
./kameloso --get-cacert --cacert=cacert.pem
```

You can supply both `--get-openssl` and `--get-cacert` at the same time for a one-time setup.

### Why not use Windows' own Secure Channel SSL?

Ideally we would, but there are no ready D libraries for it.