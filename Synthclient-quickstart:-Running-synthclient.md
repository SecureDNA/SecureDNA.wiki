# Supported distributions

SecureDNA provides its software in several different ways:

-   As an Ubuntu PPA compiled for:
    -   `amd64` (for Ubuntu 22.04 and later) and
    -   `arm64` (for Debian Bookworm and later)
-   As a Red Hat RPM, compiled for:
    -   `amd64` (for CentOS Stream release 9 and later)
	-   `arm64` (for CentOS Stream release 9 and later)
-   As docker/podman `amd64` images, in two flavors:
    -   minimal-size (containing just `synthclient`), or
    -   also including certificate-management tools (especially useful
        for provisioning multiple benchtop synthesizers via scripting)

Thus, you may run `synthclient` either

-   as a standalone binary, or
-   inside a docker/podman container.

Please note:

-   Before running `synthclient`, you must obtain authorization
    certificates from [SecureDNA](https://securedna.org/start):
    -   The simplest method, suitable for centralized providers or (when
        necessary) biosafety authorities, is to use our web-based form at
        <https://securedna.org/cert-request/>.
    -   However, benchtop synthesis vendors should have one token per
        machine, and it's simplest to automate that using simple
        scripting and the certificate-manipulation binaries. These
        available either:
        -   from the PPA, as shown in the section *Installing the PPA*,
            or
        -   from the RPM, as shown in the section *Installing the RPM*,
            or
        -   via the docker/podman `synthclient-tools` container image,
            as shown in the section *Installing the container image*.
-   Follow the instructions in *Obtaining certificates*.
-   Once you have obtained certificates, you may run the `synthclient`
    binary as detailed in the section *Running synthclient*.

# Installing the PPA

These instructions are for Debian distributions, such as Ubuntu.

To run `synthclient` or the certificate-handling tools directly on your
machine, without a container, you should download the PPA:

``` bash
$ curl -sSL https://securedna.github.io/ppa/deb/securedna-keyring.gpg | \
  sudo tee /usr/share/keyrings/securedna-keyring.gpg > /dev/null
$ echo "deb [signed-by=/usr/share/keyrings/securedna-keyring.gpg] \
  https://securedna.github.io/ppa/deb ./" | \
  sudo tee /etc/apt/sources.list.d/securedna.list > /dev/null
$ sudo apt update
$ sudo apt install synthclient
```

This will install the `synthclient` binary, as well as several ancillary
binaries whose names all start with `sdna` and are used to handle
certificate provisioning.

# Installing the RPM

These instructions are for Red Hat distributions, such as CentOS.

To run `synthclient` or the certificate-handling tools directly on your
machine, without a container, you should download the RPM:

``` bash
$ sudo rpmkeys --import https://securedna.github.io/ppa/rpm/securedna-keyring.asc
```
Then, depending on your architecture, one of
```bash
sudo yum install -y \
  https://securedna.github.io/ppa/rpm/synthclient-latest.x86_64.rpm
```
or
```bash
sudo yum install -y \
  https://securedna.github.io/ppa/rpm/synthclient-latest.aarch64.rpm
```

# Installing the container image

These instructions are suitable when the host software is neither
Debian- nor Red Hat-derived, or is some unusual CPu architecture, or the
host OS is too old to run the `synthclient` binary directly.

Two container images are available:

-   a minimal-size image containing just `synthclient`:
    -   `docker pull ghcr.io/securedna/synthclient`
-   an image containing both `synthclient` and the tools required to
    request a certificate and generate authorization tokens:
    -   `docker pull ghcr.io/securedna/synthclient-tools`

# Where to run `synthclient`

`synthclient` may be run in several places:

-   For centralized synthesis providers, `synthclient` may be run either
    on-premises or in the cloud. More than one copy may be run for
    load-sharing, failover redundancy, or because the provider is
    geographically distributed.
-   Benchtop manufacturers should run one `synthclient` per
    installation, which may depend on the deployed architecture:
    -   For benchtop synthesizers which have a centralized "smart"
        controller on the customer premises, but synthesizers/printers
        with little or no intelligence or UI, `synthclient` should
        probably run on the "smart" controller.
    -   If the benchtop *does* have more intelligence than a basic
        microcontroller, `synthclient` should run inside the benchtop if
        possible. (Even a Raspberry Pi 4B is plenty fast.)
    -   For benchtops which are standalone devices without a
        per-customer on-site controller, `synthclient` should run inside
        the benchtop itself.
    -   For benchtops which are entirely controlled via some connection
        from the cloud, `synthclient` should run in the cloud as part of
        that controller.

# Running `synthclient`

You may run `synthclient` as either a standalone binary or as a
docker/podman container image. In both cases, note that `synthclient` is
designed to run as a persistent server. `synthclient` finds appropriate
SecureDNA backend servers on startup, and this process may take a few
seconds; connecting to its API during that interval will simply wait,
rather than being rejected. After startup, connections are accepted
instantly. If running standalone, you may find that `systemd` is useful
for starting the binary, or restarting it after upgrading; similar
services exist for docker/podman.

## Using TLS

`synthclient` always communicates with SecureDNA's servers using TLS
(https), but it accepts connections to its API using http or https. If
you intend to use `synthclient` in an environment where machines not
on `localhost` may communicate with its API, we suggest setting up an
encrypted connection using TLS certificates in your own certificate
hierarchy. 

Because `synthclient` can speak TLS itself, you do not need to run a
containerized `synthclient` image with a containerized `nginx` image
just to use TLS with `synthclient`.

The first step towards using TLS is to obtain a set of TLS
certificates.  These are available from a number of organizations,
including free ones from [Let's Encrypt](https://letsencrypt.org). If
you are already using TLS-capable servers in your organization, it is
likely that your IT department already has or can obtain suitable TLS
certificates for use with `synthclient`.

You will need two files:
* A full-chain certificate, in PEM format. This file is public, and
  its contents are in fact offered as part of every TLS connection, so
  the other end of the connection can verify its authenticity. This
  file consists of your certificate, and every certificate above it in
  the PKI chain, except for the root.
* A TLS private key, in PEM format. This file is private, and should
  not be shared.
  
The full-chain certificate file should look something like this:
```
-----BEGIN CERTIFICATE-----
TUpiruvwD8uU/NKEKhY2PYbVPr5yvGUDEsJNyU4ba9wM71jXLUgAS+2ty2QgsqjC
gW6jNWIqb5HKPZ2owW4hq4nSH0eNA4oelleyYtxrBVhBFsxJZyfObAFblUS2Wm4j
...
RdU9BCB6WwhDDVyJyAwSIPK0RKgg4yr0MSHBEdD6aiAzMZ8Xu7p/2QEo25Gcoao1
W/P3EU0xi8SSV87IZHRNBcDvE2PJZXTW+uUyMJ7lkpdS4ucEX5qCq21ma4Uu2dQb
-----END CERTIFICATE-----

-----BEGIN CERTIFICATE-----
BjGbmrIIznmzsZ0Cb5VqN7nNUixLY0vTrxmhnKXXDoTNRBo4g++JssxcdwTfmhlm
c8sHPqpUSUuVt0KOGU1o1l7B4u5PgGBFKdVZHNBEjXY8yum0SrheYeIO+r3Rc0zI
...
euI43IwptfPW8IiIEY1pfnwUSrDroNNuLfbFQlnmjBV5whcSHpgmKLx+GGKxwtPO
jbQZOYxyW+RCAgF3Say2UyT4UeNFy+vqV2dO8oSDoVDg9xn0rIs04GPl/rBtcFBE
-----END CERTIFICATE-----

```
Note that there is more than one set `BEGIN/END` groups in this file.
They must all be present in the way you got them from your certificate
provider. Do not edit this file.


The private key file should look something like this:
```
-----BEGIN EC PARAMETERS-----
6KbDKfrVNcY=
-----END EC PARAMETERS-----
suZCNijTnV7IZ/+75Awz+u5p4umFsdJH4JBqZf8t3Sz5K1G/ukT4XI0UHpfczPTx
xD3mV0m35EopuBCaIzX01Ir34EfweYNoAtXT2pvTTvS0UVF8NqjjpVtgZFcTUNX+
cvHPo5ZADUFXPpCDxgDgcKrLK2nTbcoc3Or+fxTM68OcSXQxHOL2ep0H2CimgS2j
-----BEGIN EC PRIVATE KEY-----
```

If you get your TLS certificates from Let's Encrypt, both files will
be in the format shown above. (Note that your private key should *not*
be in PKCS8 format.)

The sections below show how to tell `synthclient` about your TLS
certificates.

## Running as a standalone binary

To start `synthclient` by hand, using the binary from the PPA:

``` bash
$ sudo synthclient \
  --token-file token.st \
  --keypair-file token.priv \
  --keypair-passphrase-file token.passphrase &
```

Note that the `token.passphrase` file should contain *passphrase B,*
as described in Quickstart document detailing how to obtain tokens via
either the [[browser|Synthclient-quickstart:-Tokens-via-browser]] or
the [[CLI|Synthclient-quickstart:-Tokens-via-CLI]].
(The contents of the file may end in a newline, because all *leading*
and *trailing* whitespace \[spaces, tabs, or newlines\] will be removed
from the passphrase before use.) If the tokens you produce are being
provisioned into individual benchtops at customer premises, it is
especially important that (a) they all use different passphrases, and
(b) none of these passphrases match *passphrase A* (again, as
described in the [[browser|Synthclient-quickstart:-Tokens-via-browser]] or
[[CLI|Synthclient-quickstart:-Tokens-via-CLI]] documentation). This is because,
without taking special precautions, a machine under customer control is
subject to a variety of attacks which may be able to read its local
filesystem.

Note also that the example above assumes you are running `synthclient`
as root, which is necessary if you intend to serve traffic on the
default port (80), because binding that port requires elevated
privileges. If you don't need to use port 80 (e.g., `synthclient` is
having its connections proxied via an https server on port 443, or your
internal software can be configured to use an unprivileged port), you
can also start `synthclient` using whatever other port you desire, such
as:

``` bash
$ synthclient --port 8080 ...
```

To use your TLS certificate with `synthclient`, use this configuration:
```bash
$ sudo synthclient \
  --token-file token.st \
  --keypair-file token.priv \
  --keypair-passphrase-file token.passphrase \
  --tls-certificate /path/to/your/tls-cert.pem \
  --tls-private-key /path/to/your/tls-private-key.pem &
```

If you enable TLS, http connections to synthclient will be
automatically redirected to https.  If for some reason you
need to run https on a nonstandard port, use `--tls-port`.

By default, `synthclient` allows every IP address to connect to its
API port, constrained only by the behavior of the firewall on the
local machine. However, you may instruct `synthclient` to restrict
the ability to connect to this port to only other processes on the
local machine, by specifying that `synthclient` should bind to the
loopback address. You can do this as follows:
```bash
  --port 127.0.0.1:80
```
or
```bash
  --tls-port 127.0.0.1:443
```

## Running as a container image

You can always get the latest image via
`docker pull ghcr.io/securedna/synthclient`.

You must put the token you have generated from the cert provided by
SecureDNA somewhere the image can find it. For the example below, we
assume you have put it in `/usr/share/securedna-certificates/`, but the
particular directory is your choice.

You do not need to run `synthclient` as root unless you'd like it to bind to ports
below 1024, and inside a container, there is no reason to do so. Therefore, the
examples below run `synthclient` as the user who is running the container, whom
we presume is not root.

To start `synthclient`:

``` bash
$ docker run --name synthclient \
  --env SECUREDNA_PORT=8080 \
  --env SECUREDNA_SYNTHCLIENT_TOKEN_FILE="/certs/token.st" \
  --env SECUREDNA_SYNTHCLIENT_KEYPAIR_FILE="/certs/token.priv" \
  --env SECUREDNA_SYNTHCLIENT_KEYPAIR_PASSPHRASE_FILE="/certs/token.passphrase" \
  --volume /usr/share/securedna-certificates:/certs/:z \
  --user $(id -u):$(id -g) \
  --detach \
  -p 80:8080 \
  ghcr.io/securedna/synthclient \
  ./synthclient
```

Be careful about punctuation in the `--volume` parameter; in particular,
ensure that you are using `/certs/` (an absolute path) and not `certs/`.
The latter is a relative path and is likely not the location you expect.
Also, note that the `PORT` environment variable does *not* have
`SYNTHCLIENT` in its name.

To use your TLS certificate with `synthclient`, use this configuration:
```bash
$ docker run --name synthclient \
  --env SECUREDNA_PORT=8080 \
  --env SECUREDNA_TLS_PORT=8443 \
  --env SECUREDNA_TLS_CERTIFICATE="/certs/tls-cert.pem" \
  --env SECUREDNA_TLS_PRIVATE_KEY="/certs/tls-private-key.pem" \
  --env SECUREDNA_SYNTHCLIENT_TOKEN_FILE="/certs/token.st" \
  --env SECUREDNA_SYNTHCLIENT_KEYPAIR_FILE="/certs/token.priv" \
  --env SECUREDNA_SYNTHCLIENT_KEYPAIR_PASSPHRASE_FILE="/certs/token.passphrase" \
  --volume /usr/share/securedna-certificates:/certs/:z \
  --user $(id -u):$(id -g) \
  --detach \
  -p 80:8080 \
  -p 443:8443 \
  ghcr.io/securedna/synthclient \
  ./synthclient
```
Note that in addition to adding the two `--env` lines for your TLS
certificate, additional port binding were added for `443:8443`.
If you never want to serve http at all, simply delete both lines
mentioning `8080`; but leaving them there is harmless and can
improve ease of use, because if you have enabled TLS, http
connections will be automatically redirected to https.  Finally,
note that the `TLS` and/or `PORT` environment variables above
do *not* have `SYNTHCLIENT` in their names.

If you wish to restrict which machines may connect to your
`synthclient` container, you should either configure docker's
networking (see docker's documentation), or use your firewall.

## Storing keys

`synthclient` reads its private key and passphrase from a pathname,
but some users may prefer not to store their contents in any
filesystem, even an encrypted one. Because `synthclient` does not seek
its input, it can also read these from a named pipe. For example, if
you run `mkfifo pipe.priv`, and assuming for simplicity that the
passphrase is in an environment variable called `k`, you could then
supply the passphrase via (in `bash`):
```bash
while : ; do echo "$k" > pipe.priv; done
```
running in some other process, which will supply the
passphrase to `synthclient` on every startup. Note that this is just
an example; using a real key manager would involve other details
specific to the particular installation.

Note also that, under Linux, the CLI tools can also write such
things directly to pipes, so they never need hit a real filesystem.

# Connecting to `synthclient`

Once you have `synthclient` running locally, you can talk to it by
submitting requests to the API (see the [[Synthclient API]])
or using the [web visualizer](https://pages.securedna.org/web-interface/).

## Automated use

The primary mode of operation for `synthclient` is automated use: Some
portion of your order-processing workflow should make calls on the
endpoint described in the [[Synthclient API]],
sending it FASTA files to screen, and returning the results to your
workflow. If your workflow sees `synthesis_permission: "denied"`, then
your customer has asked you to synthesize a hazard for which an
appropriate exemption list token has not been provided. Additional
fields in the response detail what sorts of hazards were found, and
where in the order they occurred.

## Using the visualizer

As a lower-volume alternative, designed for human use, `synthclient`
includes a built-in web UI endpoint, which takes the normal output from
`synthclient` and renders it into a human-readable visualization of
where hazards were found in the submitted order. This is called the
*demo page,* and can be pointed at any `synthclient` instance. Note that
this demo page is simply a connector between your local `synthclient`
and a human-comprehensible visualization of its results: Even though
your browser initially fetches this page from SecureDNA, the page itself
is only rendering results from the URL you provide, and is not sending
data anywhere else.

To use the demo page, enter the URL of your `synthclient`, e.g.
[`http://localhost:1234`](http://localhost:1234). You should see the
"client" and "database" fields at the top of the page take on the values
reported by your `synthclient` instance. Now you can submit FASTA
strings and see a visualization of hazard hits when the result is
denied. The total light gray strip represents the submitted record; the
colored strips represent regions recognized as matching the organisms
listed at the bottom. You can hover the mouse over an organism name or
accession number to highlight its hit regions. You can also click an
organism name to copy its hit regions as a FASTA file.

# Rate limits

`synthclient` sends your synthesizer token along with each screening
request, and this token authorizes up to a certain number of nucleotides
per day to be screened. You pick what that limit is using the
`--rate-limit` command-line parameter above. *However*:

-   If you generate a token with an absurdly high limit for your
    business, SecureDNA may deny and/or revoke the token on first use,
    regardless of the actual number of nucleotides requested.
-   If you generate a very low limit, you are likely to exceed it
    accidentally. However, you can fix this yourself, by generating a
    new token with a more appropriate limit.
-   SecureDNA does not necessarily cap the number of nucleotides
    screened exactly by the limit you specify; the limit is more
    properly a hint to abuse-detection automation. In particular,
    sometimes an order will be flagged as containing a hazard, and the
    customer may have to resubmit the order to the provider either with
    an appropriate exemption list, or without the hazard. (For example,
    in some cases, an accidental single hit in a large oligo library can
    simply be dropped with no effect on the overall lab procedure.) When
    this happens, the customer may immediately resubmit a fixed order to
    the provider, and occasional screening rejections of this sort
    typically should not be taken into account as far as potential abuse
    goes. This means that you need not necessarily overestimate your
    total rate just to handle the occasional screening rejection;
    SecureDNA will apply appropriate adjustments based on the incoming
    requests.

In the unlikely event that SecureDNA detects what appears to be
deliberate abuse, such as an attempt to execute a denial-of-service
attack or compromise the database, SecureDNA may take one or all of the
following actions, at its discretion:

-   SecureDNA may return a "too many requests" sort of error. The rate
    limit is computed as a window over all requests in the last 24
    hours, so exceeding the rate limit may require that you wait until
    the oldest request in that window has aged out.
-   SecureDNA may revoke the synthesizer token corresponding to this
    order, either temporarily or permanently. While this token is
    revoked, all attempts to screen using it will be rejected
    immediately.
-   In the event that the token is revoked for obvious abuse, and a new
    token is generated from the same certificate and (for benchtops) for
    the same machine serial number, SecureDNA will likely treat the new
    token as a fresh start. *However*, if the new token is also abused,
    SecureDNA may conclude that your token-issuance infrastructure is
    itself compromised, and may revoke your certificate. This will deny
    you the ability to use *any* tokens created from that certificate.
    If this occurs, you will have to contact SecureDNA to obtain a new
    certificate after determining how your certificate private key and
    passphrase were misused.

This quickstart does not detail the procedure, but advanced providers
may obtain and provision their own intermediate certificates (one level
up from leaf certificates), thus enabling themselves to have several
different trees of certificates. This can enable large providers to
handle situations such as:

-   A bug in one particular product or company department accidentally
    tries to screen billions of nucleotides forever
-   One particular model of benchtop is compromised and is drafted into
    a botnet which constantly tries to screen fraudulent orders

In these cases, having subtrees means that when SecureDNA revokes the
cert of one set of malfunctioning tokens, the rest of them still
function, limiting the effects and allowing easier recovery.
