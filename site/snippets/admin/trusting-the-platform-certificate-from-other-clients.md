<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

Clients that are not written in Java, such as [pyegeria](/concepts/pyegeria), Jupyter notebooks and `curl`, can not use the PKCS#12 `truststore.p12`.  Instead, they check the OMAG Server Platform's certificate against the certificate authority (CA) certificates in a PEM file.

From release 6.3, the [example certificates :material-github:](https://github.com/odpi/egeria/tree/main/open-metadata-resources/open-metadata-deployment/certificates){ target=gh } include this file: [`EgeriaCAChain.cert.pem` :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-resources/open-metadata-deployment/certificates/EgeriaCAChain.cert.pem){ target=gh }.  It holds the Egeria root and intermediate CA certificates.  These CAs signed the example certificate in the platform's `keystore.p12`, which is the certificate that the platform's assembly and the `odpi/egeria-platform` container image use.  The file has no private keys, so it needs no password and can be shared freely.

The example certificate is only valid for the host names `localhost` and `host.docker.internal`, and the IP address `127.0.0.1`.  A client that calls the platform by any other name rejects the certificate, even when it trusts the CA.  For example, `curl` reports `no alternative certificate subject name matches target host name`.  To call the platform by another name, add the name to `SAN` in `gensamplecerts.sh` and [create your own certificates](#creating-your-own-certificates).

=== "curl"
    Pass the file with `--cacert`:

    ```bash
    $ curl --cacert EgeriaCAChain.cert.pem https://localhost:7443/open-metadata/platform-services/server-platform/origin
    ```

=== "pyegeria"
    pyegeria does not check the platform's certificate unless you turn the check on.  From pyegeria 6.3.0, set `PYEGERIA_SSL_VERIFY` to `true` to turn it on, and set `PYEGERIA_CA_BUNDLE` to the path of the PEM file:

    ```bash
    $ export PYEGERIA_SSL_VERIFY=true
    $ export PYEGERIA_CA_BUNDLE=/path/to/EgeriaCAChain.cert.pem
    ```

    * The same values can be set with `Pyegeria SSL Verify` and `Pyegeria CA Bundle` in the `Environment` section of pyegeria's `config.json`.  The environment variables take precedence.
    * They are read when pyegeria is imported, so restart the Python kernel of a Jupyter notebook after changing them.  They also apply to the Hey Egeria and Dr.Egeria commands that are installed with pyegeria.
    * `PYEGERIA_CA_BUNDLE` is ignored unless `PYEGERIA_SSL_VERIFY` is on.  If the check is on and no PEM file is set, pyegeria trusts the public CAs, which do not include the Egeria CAs.
    * If the PEM file does not exist, pyegeria fails when it is imported, rather than skipping the check.

=== "Python requests"
    Pass the path of the file in the `verify` parameter:

    ```python
    import requests

    response = requests.get("https://localhost:7443/open-metadata/platform-services/server-platform/origin",
                            verify="/path/to/EgeriaCAChain.cert.pem")
    ```

    Alternatively, set the `REQUESTS_CA_BUNDLE` environment variable to the path of the file.  `requests` does not use `SSL_CERT_FILE`.

=== "Other tools"
    Many other clients and libraries, including Python's `ssl` module (and so `urllib`) and `httpx`, read the path of the file from the `SSL_CERT_FILE` environment variable.

!!! warning "The PEM file replaces the default list of CAs"
    `PYEGERIA_CA_BUNDLE`, `REQUESTS_CA_BUNDLE` and `SSL_CERT_FILE` replace the public CAs that Python trusts by default, rather than adding to them.  If the same program also calls services with public certificates, give it a PEM file that holds both.  For example, this command adds `EgeriaCAChain.cert.pem` to a copy of the public CAs supplied by the `certifi` package, which `requests` and `httpx` install:

    ```bash
    $ cat "$(python -m certifi)" EgeriaCAChain.cert.pem > egeria-and-public-cas.pem
    ```

If the platform uses [your own certificates](#creating-your-own-certificates), use the certificates of the CA that signed them instead.  If you only have them in a PKCS#12 truststore, `openssl` can write them out in PEM format.  It asks for the truststore's password.

```bash
$ openssl pkcs12 -in truststore.p12 -nokeys -out my-ca.pem
```
