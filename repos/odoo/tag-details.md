<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `odoo`

-	[`odoo:18`](#odoo18)
-	[`odoo:18.0`](#odoo180)
-	[`odoo:18.0-20261215`](#odoo180-20261215)
-	[`odoo:19`](#odoo19)
-	[`odoo:19.0`](#odoo190)
-	[`odoo:19.0-20261215`](#odoo190-20261215)
-	[`odoo:20`](#odoo20)
-	[`odoo:20.0`](#odoo200)
-	[`odoo:20.0-20261215`](#odoo200-20261215)
-	[`odoo:latest`](#odoolatest)

## `odoo:18`

```console
$ docker pull odoo@sha256:bf0c1fe6c9ae385b1443deaa621bbc303c7411c1d716d45c151f41c61233cf43
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:18` - linux; amd64

```console
$ docker pull odoo@sha256:e12de5f2d2bf0ab6c13d998d278eb3fcb5ba9a4184a92ac0cb25c6d0c442902b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **680.3 MB (680298095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e02368e20be71d38e77be4ff53f88b168b3839f615a5ed8e4ce1cb62486c49f8`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:01 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:01 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:01 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:01 GMT
ARG TARGETARCH=amd64
# Tue, 15 Dec 2026 20:26:01 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:13 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:13 GMT
ENV ODOO_VERSION=18.0
# Tue, 15 Dec 2026 20:29:13 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:13 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Tue, 15 Dec 2026 20:30:31 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:31 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:31 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:31 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:31 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8060f3e6d07381d1b00ae5667b1520cc80a6fafe7506e7f4ae9ac6de6a9c0703`  
		Last Modified: Tue, 15 Dec 2026 20:32:00 GMT  
		Size: 242.4 MB (242428799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:645bc16686d1ca9b60ed7850ddff5903bc6bc4fb6cfbe71581c543d81798a147`  
		Last Modified: Tue, 15 Dec 2026 20:31:52 GMT  
		Size: 14.2 MB (14228704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbe2f1726342fd5173e854d33a7c41f1a603c3780b78d1f3fe13beafae3359a1`  
		Last Modified: Tue, 15 Dec 2026 20:31:51 GMT  
		Size: 883.5 KB (883478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcb57a2294f45fc7339283dfbf9cae715d6b454d4ccc47717a01c8d2c3c66448`  
		Last Modified: Tue, 15 Dec 2026 20:32:03 GMT  
		Size: 393.0 MB (392960498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:960411c32ed3d246ffcd7982f04f49fc6be23b6946fd497c580006c6e2c1487e`  
		Last Modified: Tue, 15 Dec 2026 20:31:52 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f0493fb7d479381d18df45529e2dc45057bb364b840aa4fad07547fc95b7809`  
		Last Modified: Tue, 15 Dec 2026 20:31:53 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d227ccafabcf7d8016c44714dc5ba12afecd02b2abab50bc49d410545c96aad`  
		Last Modified: Tue, 15 Dec 2026 20:31:54 GMT  
		Size: 595.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e21cba9875f6104a8f480a0dd19b19dafcb8cf73d27a01697826211451a36ab`  
		Last Modified: Tue, 15 Dec 2026 20:31:55 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:43d5831fd1a4d4a0a9ce7e387ae930b67bd9fd7070a2eff73308cf2a1db26121
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44103742 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b552103ceb30bfe2f35ded3c780d068fca55608d6d6e75cb3d48e08ee0074dbc`

```dockerfile
```

-	Layers:
	-	`sha256:995b6cd23be74159ad26993996bdf6323184db5a39b7ec1a2167c6db954015ec`  
		Last Modified: Tue, 15 Dec 2026 20:31:54 GMT  
		Size: 44.1 MB (44076545 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7179f28408deb9dc3800d12ec59ba364cadf218be3f39977a37f197d043fc7`  
		Last Modified: Tue, 15 Dec 2026 20:31:51 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:7598d25c2eb84f4d4bacad4a2baccf81bdb33e3dabbcb81f66becbdf9fac189a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **676.6 MB (676578496 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2eb4921873a6c0f03b67fa5a074296abd5f02aac53b84892a415655718aca0a4`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:16 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:16 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:16 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:16 GMT
ARG TARGETARCH=arm64
# Tue, 15 Dec 2026 20:26:16 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:24 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:19 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:19 GMT
ENV ODOO_VERSION=18.0
# Tue, 15 Dec 2026 20:29:19 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:19 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Tue, 15 Dec 2026 20:30:45 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:45 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:45 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:45 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:45 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:393f8a70d99a2760c9627026b736f96ae1a5dda347926b7c0784e11976846b93`  
		Last Modified: Tue, 15 Dec 2026 20:32:25 GMT  
		Size: 239.7 MB (239687561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b59f4dcc6e632fa600e529d705e83255eaecdcd7667d11d175229bb950d66b`  
		Last Modified: Tue, 15 Dec 2026 20:32:15 GMT  
		Size: 14.2 MB (14206896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75fcfb47e3ba2b653ad7a829ae176b82bde04451be378186078529791705ad84`  
		Last Modified: Tue, 15 Dec 2026 20:32:14 GMT  
		Size: 883.5 KB (883461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dd33d7f58f5393c14bdcba304476cb313b7dd937e9a667ce4439a4659930722`  
		Last Modified: Tue, 15 Dec 2026 20:32:27 GMT  
		Size: 392.8 MB (392833408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57a6b992a2811ba479d085174b2a9ff2b6321fa7cb9b5ca34374caa42f2fd8ee`  
		Last Modified: Tue, 15 Dec 2026 20:32:15 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa8b113ec3a6eedd1da57e4bcf661bf70c2ff86fcd048531d905a6fbad6b65a0`  
		Last Modified: Tue, 15 Dec 2026 20:32:16 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4a29b0a1e1a608b9a49e7e16107bc01839dc375575ccafd55a87dbd24f4f33d`  
		Last Modified: Tue, 15 Dec 2026 20:32:17 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fac6ca110fefe1314b9be01c027af42517b4ce84452dc70b407a928b2e51eaec`  
		Last Modified: Tue, 15 Dec 2026 20:32:18 GMT  
		Size: 872.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:451638e35117c5b657559386402a931780acfdc66c516c2ff923fa36e55e965b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44111165 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:788ea24db2a7e17d0077ca978f3e11a5328a179b1a0e5cd5d1d904269a521aec`

```dockerfile
```

-	Layers:
	-	`sha256:7ab53a7755e42856bd9008ffac105bcd3a80be9b217ab24be253b7533b2dd76b`  
		Last Modified: Tue, 15 Dec 2026 20:32:17 GMT  
		Size: 44.1 MB (44083817 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b8a92c12ae789c6e62942c63f6e8c51fe0acec1780200fb5e96b2bc7b270f51e`  
		Last Modified: Tue, 15 Dec 2026 20:32:14 GMT  
		Size: 27.3 KB (27348 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18` - linux; ppc64le

```console
$ docker pull odoo@sha256:b794f2e0283707c49084e27c984cd8411fb3e5b05db85b497bbbfbbc454da44b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.6 MB (695637690 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29867d047bedbe9a262949eab6e14fec70fcaf651a953eea3ec01727b0930e38`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:54:55 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:54:55 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:54:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:54:55 GMT
ARG TARGETARCH=ppc64le
# Wed, 02 Dec 2026 05:54:55 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:55:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
ENV ODOO_VERSION=18.0
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_RELEASE=20261203
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
# Thu, 03 Dec 2026 23:54:25 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:54:26 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:54:26 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:54:27 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:54:27 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:54:27 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:54:27 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:54:27 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:54:27 GMT
USER odoo
# Thu, 03 Dec 2026 23:54:27 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:54:27 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ee226150282f106cb57cc66332332871c7190eb02e5c636033b1765d57e7c38`  
		Last Modified: Wed, 02 Dec 2026 06:05:03 GMT  
		Size: 252.1 MB (252080538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d0fcb343768385e89d0a44670da6bf2e1733c839256c1d1087e3b6d3b3f97b5`  
		Last Modified: Wed, 02 Dec 2026 06:04:54 GMT  
		Size: 14.8 MB (14765182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d47a1f53d8fb5fc6eee2dd96de8e7f17ed5878a7df3be248685013c9fc7a13f6`  
		Last Modified: Wed, 02 Dec 2026 06:04:52 GMT  
		Size: 883.2 KB (883163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7b86716796bc8b5edab5e4c4eaa204531269cddde186a441ad63cb9f6b1635f`  
		Last Modified: Thu, 03 Dec 2026 23:57:42 GMT  
		Size: 393.5 MB (393496228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ec4a33d112c74bae0526fdf0bbf839c6ff614fbaec94fbab3287b719094e48f`  
		Last Modified: Thu, 03 Dec 2026 23:57:34 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24a04a7844a47f9157349fd9fd410f06ab00aa017997d56c27a581ec89a86efe`  
		Last Modified: Thu, 03 Dec 2026 23:57:34 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98d3d793957071905943b9ac0a71f3e76eff81accae5a7700dc6f1f9020c2c0a`  
		Last Modified: Thu, 03 Dec 2026 23:57:34 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d282d2c11af1849805bb7343b5cd43a5e2a6d7212f7d042d6729001c1c38ad`  
		Last Modified: Thu, 03 Dec 2026 23:57:35 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:d6efe6669519f7481f8f68dfecaa86e0aa553d0f7aa179c68ba6c0c2fbcd502d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44094485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:302bd9a5e8628daa3f8e965894bca58c9b13ab92608a7095507fe3b03431d872`

```dockerfile
```

-	Layers:
	-	`sha256:8a6eaaaa7876b8e9f87a1303030ed2f2c56b408e88e88b1de95832063a74807e`  
		Last Modified: Thu, 03 Dec 2026 23:57:36 GMT  
		Size: 44.1 MB (44067232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f6a3ead661bb4392918682799a6ee42b1792f8d7692a01c51510c2d4fc807c49`  
		Last Modified: Thu, 03 Dec 2026 23:57:34 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:18.0`

```console
$ docker pull odoo@sha256:bf0c1fe6c9ae385b1443deaa621bbc303c7411c1d716d45c151f41c61233cf43
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:18.0` - linux; amd64

```console
$ docker pull odoo@sha256:e12de5f2d2bf0ab6c13d998d278eb3fcb5ba9a4184a92ac0cb25c6d0c442902b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **680.3 MB (680298095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e02368e20be71d38e77be4ff53f88b168b3839f615a5ed8e4ce1cb62486c49f8`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:01 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:01 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:01 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:01 GMT
ARG TARGETARCH=amd64
# Tue, 15 Dec 2026 20:26:01 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:13 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:13 GMT
ENV ODOO_VERSION=18.0
# Tue, 15 Dec 2026 20:29:13 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:13 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Tue, 15 Dec 2026 20:30:31 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:31 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:31 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:31 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:31 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8060f3e6d07381d1b00ae5667b1520cc80a6fafe7506e7f4ae9ac6de6a9c0703`  
		Last Modified: Tue, 15 Dec 2026 20:32:00 GMT  
		Size: 242.4 MB (242428799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:645bc16686d1ca9b60ed7850ddff5903bc6bc4fb6cfbe71581c543d81798a147`  
		Last Modified: Tue, 15 Dec 2026 20:31:52 GMT  
		Size: 14.2 MB (14228704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbe2f1726342fd5173e854d33a7c41f1a603c3780b78d1f3fe13beafae3359a1`  
		Last Modified: Tue, 15 Dec 2026 20:31:51 GMT  
		Size: 883.5 KB (883478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcb57a2294f45fc7339283dfbf9cae715d6b454d4ccc47717a01c8d2c3c66448`  
		Last Modified: Tue, 15 Dec 2026 20:32:03 GMT  
		Size: 393.0 MB (392960498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:960411c32ed3d246ffcd7982f04f49fc6be23b6946fd497c580006c6e2c1487e`  
		Last Modified: Tue, 15 Dec 2026 20:31:52 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f0493fb7d479381d18df45529e2dc45057bb364b840aa4fad07547fc95b7809`  
		Last Modified: Tue, 15 Dec 2026 20:31:53 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d227ccafabcf7d8016c44714dc5ba12afecd02b2abab50bc49d410545c96aad`  
		Last Modified: Tue, 15 Dec 2026 20:31:54 GMT  
		Size: 595.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e21cba9875f6104a8f480a0dd19b19dafcb8cf73d27a01697826211451a36ab`  
		Last Modified: Tue, 15 Dec 2026 20:31:55 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:43d5831fd1a4d4a0a9ce7e387ae930b67bd9fd7070a2eff73308cf2a1db26121
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44103742 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b552103ceb30bfe2f35ded3c780d068fca55608d6d6e75cb3d48e08ee0074dbc`

```dockerfile
```

-	Layers:
	-	`sha256:995b6cd23be74159ad26993996bdf6323184db5a39b7ec1a2167c6db954015ec`  
		Last Modified: Tue, 15 Dec 2026 20:31:54 GMT  
		Size: 44.1 MB (44076545 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7179f28408deb9dc3800d12ec59ba364cadf218be3f39977a37f197d043fc7`  
		Last Modified: Tue, 15 Dec 2026 20:31:51 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:7598d25c2eb84f4d4bacad4a2baccf81bdb33e3dabbcb81f66becbdf9fac189a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **676.6 MB (676578496 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2eb4921873a6c0f03b67fa5a074296abd5f02aac53b84892a415655718aca0a4`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:16 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:16 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:16 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:16 GMT
ARG TARGETARCH=arm64
# Tue, 15 Dec 2026 20:26:16 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:24 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:19 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:19 GMT
ENV ODOO_VERSION=18.0
# Tue, 15 Dec 2026 20:29:19 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:19 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Tue, 15 Dec 2026 20:30:45 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:45 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:45 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:45 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:45 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:393f8a70d99a2760c9627026b736f96ae1a5dda347926b7c0784e11976846b93`  
		Last Modified: Tue, 15 Dec 2026 20:32:25 GMT  
		Size: 239.7 MB (239687561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b59f4dcc6e632fa600e529d705e83255eaecdcd7667d11d175229bb950d66b`  
		Last Modified: Tue, 15 Dec 2026 20:32:15 GMT  
		Size: 14.2 MB (14206896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75fcfb47e3ba2b653ad7a829ae176b82bde04451be378186078529791705ad84`  
		Last Modified: Tue, 15 Dec 2026 20:32:14 GMT  
		Size: 883.5 KB (883461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dd33d7f58f5393c14bdcba304476cb313b7dd937e9a667ce4439a4659930722`  
		Last Modified: Tue, 15 Dec 2026 20:32:27 GMT  
		Size: 392.8 MB (392833408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57a6b992a2811ba479d085174b2a9ff2b6321fa7cb9b5ca34374caa42f2fd8ee`  
		Last Modified: Tue, 15 Dec 2026 20:32:15 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa8b113ec3a6eedd1da57e4bcf661bf70c2ff86fcd048531d905a6fbad6b65a0`  
		Last Modified: Tue, 15 Dec 2026 20:32:16 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4a29b0a1e1a608b9a49e7e16107bc01839dc375575ccafd55a87dbd24f4f33d`  
		Last Modified: Tue, 15 Dec 2026 20:32:17 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fac6ca110fefe1314b9be01c027af42517b4ce84452dc70b407a928b2e51eaec`  
		Last Modified: Tue, 15 Dec 2026 20:32:18 GMT  
		Size: 872.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:451638e35117c5b657559386402a931780acfdc66c516c2ff923fa36e55e965b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44111165 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:788ea24db2a7e17d0077ca978f3e11a5328a179b1a0e5cd5d1d904269a521aec`

```dockerfile
```

-	Layers:
	-	`sha256:7ab53a7755e42856bd9008ffac105bcd3a80be9b217ab24be253b7533b2dd76b`  
		Last Modified: Tue, 15 Dec 2026 20:32:17 GMT  
		Size: 44.1 MB (44083817 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b8a92c12ae789c6e62942c63f6e8c51fe0acec1780200fb5e96b2bc7b270f51e`  
		Last Modified: Tue, 15 Dec 2026 20:32:14 GMT  
		Size: 27.3 KB (27348 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0` - linux; ppc64le

```console
$ docker pull odoo@sha256:b794f2e0283707c49084e27c984cd8411fb3e5b05db85b497bbbfbbc454da44b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.6 MB (695637690 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29867d047bedbe9a262949eab6e14fec70fcaf651a953eea3ec01727b0930e38`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:54:55 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:54:55 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:54:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:54:55 GMT
ARG TARGETARCH=ppc64le
# Wed, 02 Dec 2026 05:54:55 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:55:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
ENV ODOO_VERSION=18.0
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_RELEASE=20261203
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
# Thu, 03 Dec 2026 23:54:25 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:54:26 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:54:26 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:54:27 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:54:27 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:54:27 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:54:27 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:54:27 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:54:27 GMT
USER odoo
# Thu, 03 Dec 2026 23:54:27 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:54:27 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ee226150282f106cb57cc66332332871c7190eb02e5c636033b1765d57e7c38`  
		Last Modified: Wed, 02 Dec 2026 06:05:03 GMT  
		Size: 252.1 MB (252080538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d0fcb343768385e89d0a44670da6bf2e1733c839256c1d1087e3b6d3b3f97b5`  
		Last Modified: Wed, 02 Dec 2026 06:04:54 GMT  
		Size: 14.8 MB (14765182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d47a1f53d8fb5fc6eee2dd96de8e7f17ed5878a7df3be248685013c9fc7a13f6`  
		Last Modified: Wed, 02 Dec 2026 06:04:52 GMT  
		Size: 883.2 KB (883163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7b86716796bc8b5edab5e4c4eaa204531269cddde186a441ad63cb9f6b1635f`  
		Last Modified: Thu, 03 Dec 2026 23:57:42 GMT  
		Size: 393.5 MB (393496228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ec4a33d112c74bae0526fdf0bbf839c6ff614fbaec94fbab3287b719094e48f`  
		Last Modified: Thu, 03 Dec 2026 23:57:34 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24a04a7844a47f9157349fd9fd410f06ab00aa017997d56c27a581ec89a86efe`  
		Last Modified: Thu, 03 Dec 2026 23:57:34 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98d3d793957071905943b9ac0a71f3e76eff81accae5a7700dc6f1f9020c2c0a`  
		Last Modified: Thu, 03 Dec 2026 23:57:34 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d282d2c11af1849805bb7343b5cd43a5e2a6d7212f7d042d6729001c1c38ad`  
		Last Modified: Thu, 03 Dec 2026 23:57:35 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:d6efe6669519f7481f8f68dfecaa86e0aa553d0f7aa179c68ba6c0c2fbcd502d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44094485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:302bd9a5e8628daa3f8e965894bca58c9b13ab92608a7095507fe3b03431d872`

```dockerfile
```

-	Layers:
	-	`sha256:8a6eaaaa7876b8e9f87a1303030ed2f2c56b408e88e88b1de95832063a74807e`  
		Last Modified: Thu, 03 Dec 2026 23:57:36 GMT  
		Size: 44.1 MB (44067232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f6a3ead661bb4392918682799a6ee42b1792f8d7692a01c51510c2d4fc807c49`  
		Last Modified: Thu, 03 Dec 2026 23:57:34 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:18.0-20261215`

```console
$ docker pull odoo@sha256:2b151e34956bcb57d14fc75d0fc4955e702a3861a2cb1a4c47e28191d922518f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `odoo:18.0-20261215` - linux; amd64

```console
$ docker pull odoo@sha256:e12de5f2d2bf0ab6c13d998d278eb3fcb5ba9a4184a92ac0cb25c6d0c442902b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **680.3 MB (680298095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e02368e20be71d38e77be4ff53f88b168b3839f615a5ed8e4ce1cb62486c49f8`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:01 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:01 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:01 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:01 GMT
ARG TARGETARCH=amd64
# Tue, 15 Dec 2026 20:26:01 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:13 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:13 GMT
ENV ODOO_VERSION=18.0
# Tue, 15 Dec 2026 20:29:13 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:13 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Tue, 15 Dec 2026 20:30:31 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:31 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:31 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:31 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:31 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:31 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8060f3e6d07381d1b00ae5667b1520cc80a6fafe7506e7f4ae9ac6de6a9c0703`  
		Last Modified: Tue, 15 Dec 2026 20:32:00 GMT  
		Size: 242.4 MB (242428799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:645bc16686d1ca9b60ed7850ddff5903bc6bc4fb6cfbe71581c543d81798a147`  
		Last Modified: Tue, 15 Dec 2026 20:31:52 GMT  
		Size: 14.2 MB (14228704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbe2f1726342fd5173e854d33a7c41f1a603c3780b78d1f3fe13beafae3359a1`  
		Last Modified: Tue, 15 Dec 2026 20:31:51 GMT  
		Size: 883.5 KB (883478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcb57a2294f45fc7339283dfbf9cae715d6b454d4ccc47717a01c8d2c3c66448`  
		Last Modified: Tue, 15 Dec 2026 20:32:03 GMT  
		Size: 393.0 MB (392960498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:960411c32ed3d246ffcd7982f04f49fc6be23b6946fd497c580006c6e2c1487e`  
		Last Modified: Tue, 15 Dec 2026 20:31:52 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f0493fb7d479381d18df45529e2dc45057bb364b840aa4fad07547fc95b7809`  
		Last Modified: Tue, 15 Dec 2026 20:31:53 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d227ccafabcf7d8016c44714dc5ba12afecd02b2abab50bc49d410545c96aad`  
		Last Modified: Tue, 15 Dec 2026 20:31:54 GMT  
		Size: 595.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e21cba9875f6104a8f480a0dd19b19dafcb8cf73d27a01697826211451a36ab`  
		Last Modified: Tue, 15 Dec 2026 20:31:55 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:43d5831fd1a4d4a0a9ce7e387ae930b67bd9fd7070a2eff73308cf2a1db26121
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44103742 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b552103ceb30bfe2f35ded3c780d068fca55608d6d6e75cb3d48e08ee0074dbc`

```dockerfile
```

-	Layers:
	-	`sha256:995b6cd23be74159ad26993996bdf6323184db5a39b7ec1a2167c6db954015ec`  
		Last Modified: Tue, 15 Dec 2026 20:31:54 GMT  
		Size: 44.1 MB (44076545 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7179f28408deb9dc3800d12ec59ba364cadf218be3f39977a37f197d043fc7`  
		Last Modified: Tue, 15 Dec 2026 20:31:51 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0-20261215` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:7598d25c2eb84f4d4bacad4a2baccf81bdb33e3dabbcb81f66becbdf9fac189a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **676.6 MB (676578496 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2eb4921873a6c0f03b67fa5a074296abd5f02aac53b84892a415655718aca0a4`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:16 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:16 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:16 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:16 GMT
ARG TARGETARCH=arm64
# Tue, 15 Dec 2026 20:26:16 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:24 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:19 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:19 GMT
ENV ODOO_VERSION=18.0
# Tue, 15 Dec 2026 20:29:19 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:19 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Tue, 15 Dec 2026 20:30:45 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:45 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:45 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:45 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:45 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:45 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:393f8a70d99a2760c9627026b736f96ae1a5dda347926b7c0784e11976846b93`  
		Last Modified: Tue, 15 Dec 2026 20:32:25 GMT  
		Size: 239.7 MB (239687561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b59f4dcc6e632fa600e529d705e83255eaecdcd7667d11d175229bb950d66b`  
		Last Modified: Tue, 15 Dec 2026 20:32:15 GMT  
		Size: 14.2 MB (14206896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75fcfb47e3ba2b653ad7a829ae176b82bde04451be378186078529791705ad84`  
		Last Modified: Tue, 15 Dec 2026 20:32:14 GMT  
		Size: 883.5 KB (883461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dd33d7f58f5393c14bdcba304476cb313b7dd937e9a667ce4439a4659930722`  
		Last Modified: Tue, 15 Dec 2026 20:32:27 GMT  
		Size: 392.8 MB (392833408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57a6b992a2811ba479d085174b2a9ff2b6321fa7cb9b5ca34374caa42f2fd8ee`  
		Last Modified: Tue, 15 Dec 2026 20:32:15 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa8b113ec3a6eedd1da57e4bcf661bf70c2ff86fcd048531d905a6fbad6b65a0`  
		Last Modified: Tue, 15 Dec 2026 20:32:16 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4a29b0a1e1a608b9a49e7e16107bc01839dc375575ccafd55a87dbd24f4f33d`  
		Last Modified: Tue, 15 Dec 2026 20:32:17 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fac6ca110fefe1314b9be01c027af42517b4ce84452dc70b407a928b2e51eaec`  
		Last Modified: Tue, 15 Dec 2026 20:32:18 GMT  
		Size: 872.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:451638e35117c5b657559386402a931780acfdc66c516c2ff923fa36e55e965b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44111165 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:788ea24db2a7e17d0077ca978f3e11a5328a179b1a0e5cd5d1d904269a521aec`

```dockerfile
```

-	Layers:
	-	`sha256:7ab53a7755e42856bd9008ffac105bcd3a80be9b217ab24be253b7533b2dd76b`  
		Last Modified: Tue, 15 Dec 2026 20:32:17 GMT  
		Size: 44.1 MB (44083817 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b8a92c12ae789c6e62942c63f6e8c51fe0acec1780200fb5e96b2bc7b270f51e`  
		Last Modified: Tue, 15 Dec 2026 20:32:14 GMT  
		Size: 27.3 KB (27348 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19`

```console
$ docker pull odoo@sha256:f80a405439c87c9df187e529128a03ec6cac937e7e83072f6dde28fa9ca24bfb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:19` - linux; amd64

```console
$ docker pull odoo@sha256:5ba59274eb499b4016fa8e6cff4f01251f70998eba62f9dea53a47480e65ef2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **707.3 MB (707306948 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6223e178db5a53d4d6eb5937747fc74f532b43c1fecd31cd81ead3ca6d8df55`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:00 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:00 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:00 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:00 GMT
ARG TARGETARCH=amd64
# Tue, 15 Dec 2026 20:26:00 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:14 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:14 GMT
ENV ODOO_VERSION=19.0
# Tue, 15 Dec 2026 20:29:14 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:14 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Tue, 15 Dec 2026 20:30:43 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:44 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:44 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:44 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:44 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e87caeefcbd61bd7aecab20779f6b55fdb45cf7a3c56af94d486719bb8b2119`  
		Last Modified: Tue, 15 Dec 2026 20:32:46 GMT  
		Size: 242.4 MB (242429049 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7c9f022f9f81614e2b0c5c5949dc67922514e0d30b3cec140a19652934dc70`  
		Last Modified: Tue, 15 Dec 2026 20:32:23 GMT  
		Size: 14.2 MB (14228759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0796b6c58ae5fae9600535e42faa645cdfd58df696d3a9ed82965c2f8324ec00`  
		Last Modified: Tue, 15 Dec 2026 20:32:21 GMT  
		Size: 883.4 KB (883385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd5844d65901c53eb36641d90126da9eadd8f9c41a04f621427f8cfdfa6d675e`  
		Last Modified: Tue, 15 Dec 2026 20:33:03 GMT  
		Size: 420.0 MB (419969186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a146fdd7a7c688e247f2c21361277a0d660463d7c3269240d2e69a5e9c7ea8d7`  
		Last Modified: Tue, 15 Dec 2026 20:32:23 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17e8dda0e54bc6d6f6f7cda4eb01d306b1ce73301fb10184c92c578166135a03`  
		Last Modified: Tue, 15 Dec 2026 20:32:24 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bca0c4813cf1997b7e30ce51fd1b5c46de387c2a7410c3e8ddbdde608ac54ef4`  
		Last Modified: Tue, 15 Dec 2026 20:32:25 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1206fcbd9db0a88401580c71f36dbf0582370e1da2629708a09bb8f27ceb4cbd`  
		Last Modified: Tue, 15 Dec 2026 20:32:26 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:40bc3f013a6ddc16fd6ff290e6e25dc8a2bdc99a113621b30eafe824871d4880
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.1 MB (53147121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07de869eb44f65f12855a440a918403f9c36617c05733fac97b9c3f0b044297d`

```dockerfile
```

-	Layers:
	-	`sha256:e3d68fe2fe09918c6fe58200483b577f5c47db81c55db62e0a04cdd754a9e236`  
		Last Modified: Tue, 15 Dec 2026 20:32:27 GMT  
		Size: 53.1 MB (53119924 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ae6f8932d64ebd4efce28823ee53c769d0c379af733e7ddeea2d77fcb070516`  
		Last Modified: Tue, 15 Dec 2026 20:32:21 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:53ab7cea0620128931ead85e2e9e92b2675f314730423dbad82be0bc00858d7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **703.6 MB (703581423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40c2da381c1e37a62f4aca09e10c5bdddc17c4cd9588f3f9fcefb81d618865f9`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:16 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:16 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:16 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:16 GMT
ARG TARGETARCH=arm64
# Tue, 15 Dec 2026 20:26:16 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:24 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:17 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:17 GMT
ENV ODOO_VERSION=19.0
# Tue, 15 Dec 2026 20:29:17 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:17 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Tue, 15 Dec 2026 20:30:55 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:56 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:56 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:56 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:56 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:56 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d900993c3e94523f90890cad72b1ebdd1480c335f067b81821068bea89b749e`  
		Last Modified: Tue, 15 Dec 2026 20:32:53 GMT  
		Size: 239.7 MB (239687768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d508687171161491f6652bd8747c5017bd571c9f1e323a490505c3adaef2441`  
		Last Modified: Tue, 15 Dec 2026 20:32:44 GMT  
		Size: 14.2 MB (14206945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44117aac254577f229f87383a85b46e16677fcc4ee5f1b2794e2be9f824d363d`  
		Last Modified: Tue, 15 Dec 2026 20:32:43 GMT  
		Size: 883.5 KB (883490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1574e3b9b2df560b8ea9748074c42387324a452ced844514a76114fcde23b65e`  
		Last Modified: Tue, 15 Dec 2026 20:32:56 GMT  
		Size: 419.8 MB (419836099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdb44ef97b3b4caf0ac789f0a8af3753bd751f699e78ab4965887a3f33cba7b9`  
		Last Modified: Tue, 15 Dec 2026 20:32:44 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9acfa59d5a64c36be235dbde239aea5ce3dbb8ff9d8087018b15ec64c08a2e6a`  
		Last Modified: Tue, 15 Dec 2026 20:32:45 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2f0e6d4184ce899753102b3b6d250adb47d4e7f083bfaacad022ee898f0a54a`  
		Last Modified: Tue, 15 Dec 2026 20:32:46 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0894ab89d5b0da0d5967beca6f0fbb4b0bb67a63b6442a7953e9a9cf30800c90`  
		Last Modified: Tue, 15 Dec 2026 20:32:47 GMT  
		Size: 873.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:7657660436f047a6aa83b7949fa585cec403cf1624c227b242c0cdabcf2133b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.2 MB (53154545 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e279c8dafa2de7159b3cb1445ca8279a4c5c53bdb967e9db45704a25fe515b6`

```dockerfile
```

-	Layers:
	-	`sha256:ce9bae73ea8a0dde5000d3479d8ff2df7ea95a0c776a84b52aede513e5a21e99`  
		Last Modified: Tue, 15 Dec 2026 20:32:47 GMT  
		Size: 53.1 MB (53127196 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:88c14891f1d7c17979b0040abf8848e28fabf74b8bee80125b9e7d1a4abca216`  
		Last Modified: Tue, 15 Dec 2026 20:32:43 GMT  
		Size: 27.3 KB (27349 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19` - linux; ppc64le

```console
$ docker pull odoo@sha256:eb40816a7e71ae5c8b0d1266c344ed53fa77c35a3d9e19dcdc88fca243e01020
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **721.0 MB (720987452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c38624dfaa86a670a6e279a8582f627fbd0e0a80976dacd877acd84b98853a58`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:54:55 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:54:55 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:54:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:54:55 GMT
ARG TARGETARCH=ppc64le
# Wed, 02 Dec 2026 05:54:55 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:55:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
ENV ODOO_VERSION=19.0
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_RELEASE=20261203
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
# Thu, 03 Dec 2026 23:47:30 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:47:32 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:47:32 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:47:34 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:47:34 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:47:34 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:47:34 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:47:35 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:47:35 GMT
USER odoo
# Thu, 03 Dec 2026 23:47:35 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:47:35 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ee226150282f106cb57cc66332332871c7190eb02e5c636033b1765d57e7c38`  
		Last Modified: Wed, 02 Dec 2026 06:05:03 GMT  
		Size: 252.1 MB (252080538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d0fcb343768385e89d0a44670da6bf2e1733c839256c1d1087e3b6d3b3f97b5`  
		Last Modified: Wed, 02 Dec 2026 06:04:54 GMT  
		Size: 14.8 MB (14765182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d47a1f53d8fb5fc6eee2dd96de8e7f17ed5878a7df3be248685013c9fc7a13f6`  
		Last Modified: Wed, 02 Dec 2026 06:04:52 GMT  
		Size: 883.2 KB (883163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e62bcf5d6ef26b15ccd57325936def74414c876056ba2c6dedc2782f21915863`  
		Last Modified: Thu, 03 Dec 2026 23:52:13 GMT  
		Size: 418.8 MB (418846032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:619040e24e6d329d14d0dbac709efee6622b835265ab76fe84faef8828182b14`  
		Last Modified: Thu, 03 Dec 2026 23:52:04 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:657bd2ab62822210633319469875209e04117058c2dcb72b5b422754af30bf75`  
		Last Modified: Thu, 03 Dec 2026 23:52:04 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3789527b4d344865f7be155c143cb8e3b395255adbd21049c462e959e3de1611`  
		Last Modified: Thu, 03 Dec 2026 23:52:04 GMT  
		Size: 601.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90a6597358242dbe8b805b80a972a988511c233aaaf976d6d3861a76fb3c1a5a`  
		Last Modified: Thu, 03 Dec 2026 23:52:05 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:7a8455a0fdc672a027625b3356aee4312305e27aaeb52884448c876c403fde9c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.9 MB (52861066 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3255174ab27aad6bbc1f3be72aa01bfcfa98d21a85ad32366c039d7fc7863c1f`

```dockerfile
```

-	Layers:
	-	`sha256:fd024a487e37a2cd5d081efbac7f8b98ad9b578c37f80bb25e14edc102a8d3a7`  
		Last Modified: Thu, 03 Dec 2026 23:52:06 GMT  
		Size: 52.8 MB (52833813 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dec56925a6793f6247d9f3e7895f9ea09625dd63ccaf10f10696ae8fbd149553`  
		Last Modified: Thu, 03 Dec 2026 23:52:03 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19.0`

```console
$ docker pull odoo@sha256:f80a405439c87c9df187e529128a03ec6cac937e7e83072f6dde28fa9ca24bfb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:19.0` - linux; amd64

```console
$ docker pull odoo@sha256:5ba59274eb499b4016fa8e6cff4f01251f70998eba62f9dea53a47480e65ef2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **707.3 MB (707306948 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6223e178db5a53d4d6eb5937747fc74f532b43c1fecd31cd81ead3ca6d8df55`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:00 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:00 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:00 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:00 GMT
ARG TARGETARCH=amd64
# Tue, 15 Dec 2026 20:26:00 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:14 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:14 GMT
ENV ODOO_VERSION=19.0
# Tue, 15 Dec 2026 20:29:14 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:14 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Tue, 15 Dec 2026 20:30:43 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:44 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:44 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:44 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:44 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e87caeefcbd61bd7aecab20779f6b55fdb45cf7a3c56af94d486719bb8b2119`  
		Last Modified: Tue, 15 Dec 2026 20:32:46 GMT  
		Size: 242.4 MB (242429049 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7c9f022f9f81614e2b0c5c5949dc67922514e0d30b3cec140a19652934dc70`  
		Last Modified: Tue, 15 Dec 2026 20:32:23 GMT  
		Size: 14.2 MB (14228759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0796b6c58ae5fae9600535e42faa645cdfd58df696d3a9ed82965c2f8324ec00`  
		Last Modified: Tue, 15 Dec 2026 20:32:21 GMT  
		Size: 883.4 KB (883385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd5844d65901c53eb36641d90126da9eadd8f9c41a04f621427f8cfdfa6d675e`  
		Last Modified: Tue, 15 Dec 2026 20:33:03 GMT  
		Size: 420.0 MB (419969186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a146fdd7a7c688e247f2c21361277a0d660463d7c3269240d2e69a5e9c7ea8d7`  
		Last Modified: Tue, 15 Dec 2026 20:32:23 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17e8dda0e54bc6d6f6f7cda4eb01d306b1ce73301fb10184c92c578166135a03`  
		Last Modified: Tue, 15 Dec 2026 20:32:24 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bca0c4813cf1997b7e30ce51fd1b5c46de387c2a7410c3e8ddbdde608ac54ef4`  
		Last Modified: Tue, 15 Dec 2026 20:32:25 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1206fcbd9db0a88401580c71f36dbf0582370e1da2629708a09bb8f27ceb4cbd`  
		Last Modified: Tue, 15 Dec 2026 20:32:26 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:40bc3f013a6ddc16fd6ff290e6e25dc8a2bdc99a113621b30eafe824871d4880
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.1 MB (53147121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07de869eb44f65f12855a440a918403f9c36617c05733fac97b9c3f0b044297d`

```dockerfile
```

-	Layers:
	-	`sha256:e3d68fe2fe09918c6fe58200483b577f5c47db81c55db62e0a04cdd754a9e236`  
		Last Modified: Tue, 15 Dec 2026 20:32:27 GMT  
		Size: 53.1 MB (53119924 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ae6f8932d64ebd4efce28823ee53c769d0c379af733e7ddeea2d77fcb070516`  
		Last Modified: Tue, 15 Dec 2026 20:32:21 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:53ab7cea0620128931ead85e2e9e92b2675f314730423dbad82be0bc00858d7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **703.6 MB (703581423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40c2da381c1e37a62f4aca09e10c5bdddc17c4cd9588f3f9fcefb81d618865f9`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:16 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:16 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:16 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:16 GMT
ARG TARGETARCH=arm64
# Tue, 15 Dec 2026 20:26:16 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:24 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:17 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:17 GMT
ENV ODOO_VERSION=19.0
# Tue, 15 Dec 2026 20:29:17 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:17 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Tue, 15 Dec 2026 20:30:55 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:56 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:56 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:56 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:56 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:56 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d900993c3e94523f90890cad72b1ebdd1480c335f067b81821068bea89b749e`  
		Last Modified: Tue, 15 Dec 2026 20:32:53 GMT  
		Size: 239.7 MB (239687768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d508687171161491f6652bd8747c5017bd571c9f1e323a490505c3adaef2441`  
		Last Modified: Tue, 15 Dec 2026 20:32:44 GMT  
		Size: 14.2 MB (14206945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44117aac254577f229f87383a85b46e16677fcc4ee5f1b2794e2be9f824d363d`  
		Last Modified: Tue, 15 Dec 2026 20:32:43 GMT  
		Size: 883.5 KB (883490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1574e3b9b2df560b8ea9748074c42387324a452ced844514a76114fcde23b65e`  
		Last Modified: Tue, 15 Dec 2026 20:32:56 GMT  
		Size: 419.8 MB (419836099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdb44ef97b3b4caf0ac789f0a8af3753bd751f699e78ab4965887a3f33cba7b9`  
		Last Modified: Tue, 15 Dec 2026 20:32:44 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9acfa59d5a64c36be235dbde239aea5ce3dbb8ff9d8087018b15ec64c08a2e6a`  
		Last Modified: Tue, 15 Dec 2026 20:32:45 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2f0e6d4184ce899753102b3b6d250adb47d4e7f083bfaacad022ee898f0a54a`  
		Last Modified: Tue, 15 Dec 2026 20:32:46 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0894ab89d5b0da0d5967beca6f0fbb4b0bb67a63b6442a7953e9a9cf30800c90`  
		Last Modified: Tue, 15 Dec 2026 20:32:47 GMT  
		Size: 873.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:7657660436f047a6aa83b7949fa585cec403cf1624c227b242c0cdabcf2133b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.2 MB (53154545 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e279c8dafa2de7159b3cb1445ca8279a4c5c53bdb967e9db45704a25fe515b6`

```dockerfile
```

-	Layers:
	-	`sha256:ce9bae73ea8a0dde5000d3479d8ff2df7ea95a0c776a84b52aede513e5a21e99`  
		Last Modified: Tue, 15 Dec 2026 20:32:47 GMT  
		Size: 53.1 MB (53127196 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:88c14891f1d7c17979b0040abf8848e28fabf74b8bee80125b9e7d1a4abca216`  
		Last Modified: Tue, 15 Dec 2026 20:32:43 GMT  
		Size: 27.3 KB (27349 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0` - linux; ppc64le

```console
$ docker pull odoo@sha256:eb40816a7e71ae5c8b0d1266c344ed53fa77c35a3d9e19dcdc88fca243e01020
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **721.0 MB (720987452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c38624dfaa86a670a6e279a8582f627fbd0e0a80976dacd877acd84b98853a58`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:54:55 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:54:55 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:54:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:54:55 GMT
ARG TARGETARCH=ppc64le
# Wed, 02 Dec 2026 05:54:55 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:55:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
ENV ODOO_VERSION=19.0
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_RELEASE=20261203
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
# Thu, 03 Dec 2026 23:47:30 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:47:32 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:47:32 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:47:34 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:47:34 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:47:34 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:47:34 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:47:35 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:47:35 GMT
USER odoo
# Thu, 03 Dec 2026 23:47:35 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:47:35 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ee226150282f106cb57cc66332332871c7190eb02e5c636033b1765d57e7c38`  
		Last Modified: Wed, 02 Dec 2026 06:05:03 GMT  
		Size: 252.1 MB (252080538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d0fcb343768385e89d0a44670da6bf2e1733c839256c1d1087e3b6d3b3f97b5`  
		Last Modified: Wed, 02 Dec 2026 06:04:54 GMT  
		Size: 14.8 MB (14765182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d47a1f53d8fb5fc6eee2dd96de8e7f17ed5878a7df3be248685013c9fc7a13f6`  
		Last Modified: Wed, 02 Dec 2026 06:04:52 GMT  
		Size: 883.2 KB (883163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e62bcf5d6ef26b15ccd57325936def74414c876056ba2c6dedc2782f21915863`  
		Last Modified: Thu, 03 Dec 2026 23:52:13 GMT  
		Size: 418.8 MB (418846032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:619040e24e6d329d14d0dbac709efee6622b835265ab76fe84faef8828182b14`  
		Last Modified: Thu, 03 Dec 2026 23:52:04 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:657bd2ab62822210633319469875209e04117058c2dcb72b5b422754af30bf75`  
		Last Modified: Thu, 03 Dec 2026 23:52:04 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3789527b4d344865f7be155c143cb8e3b395255adbd21049c462e959e3de1611`  
		Last Modified: Thu, 03 Dec 2026 23:52:04 GMT  
		Size: 601.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90a6597358242dbe8b805b80a972a988511c233aaaf976d6d3861a76fb3c1a5a`  
		Last Modified: Thu, 03 Dec 2026 23:52:05 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:7a8455a0fdc672a027625b3356aee4312305e27aaeb52884448c876c403fde9c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.9 MB (52861066 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3255174ab27aad6bbc1f3be72aa01bfcfa98d21a85ad32366c039d7fc7863c1f`

```dockerfile
```

-	Layers:
	-	`sha256:fd024a487e37a2cd5d081efbac7f8b98ad9b578c37f80bb25e14edc102a8d3a7`  
		Last Modified: Thu, 03 Dec 2026 23:52:06 GMT  
		Size: 52.8 MB (52833813 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dec56925a6793f6247d9f3e7895f9ea09625dd63ccaf10f10696ae8fbd149553`  
		Last Modified: Thu, 03 Dec 2026 23:52:03 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19.0-20261215`

```console
$ docker pull odoo@sha256:720deda53aa46f75a28f46f0c567c6a6c983db231edaafd3377db9732e4f57e1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `odoo:19.0-20261215` - linux; amd64

```console
$ docker pull odoo@sha256:5ba59274eb499b4016fa8e6cff4f01251f70998eba62f9dea53a47480e65ef2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **707.3 MB (707306948 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6223e178db5a53d4d6eb5937747fc74f532b43c1fecd31cd81ead3ca6d8df55`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:00 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:00 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:00 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:00 GMT
ARG TARGETARCH=amd64
# Tue, 15 Dec 2026 20:26:00 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:14 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:14 GMT
ENV ODOO_VERSION=19.0
# Tue, 15 Dec 2026 20:29:14 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:14 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Tue, 15 Dec 2026 20:30:43 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:44 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:44 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:44 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:44 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e87caeefcbd61bd7aecab20779f6b55fdb45cf7a3c56af94d486719bb8b2119`  
		Last Modified: Tue, 15 Dec 2026 20:32:46 GMT  
		Size: 242.4 MB (242429049 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7c9f022f9f81614e2b0c5c5949dc67922514e0d30b3cec140a19652934dc70`  
		Last Modified: Tue, 15 Dec 2026 20:32:23 GMT  
		Size: 14.2 MB (14228759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0796b6c58ae5fae9600535e42faa645cdfd58df696d3a9ed82965c2f8324ec00`  
		Last Modified: Tue, 15 Dec 2026 20:32:21 GMT  
		Size: 883.4 KB (883385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd5844d65901c53eb36641d90126da9eadd8f9c41a04f621427f8cfdfa6d675e`  
		Last Modified: Tue, 15 Dec 2026 20:33:03 GMT  
		Size: 420.0 MB (419969186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a146fdd7a7c688e247f2c21361277a0d660463d7c3269240d2e69a5e9c7ea8d7`  
		Last Modified: Tue, 15 Dec 2026 20:32:23 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17e8dda0e54bc6d6f6f7cda4eb01d306b1ce73301fb10184c92c578166135a03`  
		Last Modified: Tue, 15 Dec 2026 20:32:24 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bca0c4813cf1997b7e30ce51fd1b5c46de387c2a7410c3e8ddbdde608ac54ef4`  
		Last Modified: Tue, 15 Dec 2026 20:32:25 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1206fcbd9db0a88401580c71f36dbf0582370e1da2629708a09bb8f27ceb4cbd`  
		Last Modified: Tue, 15 Dec 2026 20:32:26 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:40bc3f013a6ddc16fd6ff290e6e25dc8a2bdc99a113621b30eafe824871d4880
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.1 MB (53147121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07de869eb44f65f12855a440a918403f9c36617c05733fac97b9c3f0b044297d`

```dockerfile
```

-	Layers:
	-	`sha256:e3d68fe2fe09918c6fe58200483b577f5c47db81c55db62e0a04cdd754a9e236`  
		Last Modified: Tue, 15 Dec 2026 20:32:27 GMT  
		Size: 53.1 MB (53119924 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ae6f8932d64ebd4efce28823ee53c769d0c379af733e7ddeea2d77fcb070516`  
		Last Modified: Tue, 15 Dec 2026 20:32:21 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0-20261215` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:53ab7cea0620128931ead85e2e9e92b2675f314730423dbad82be0bc00858d7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **703.6 MB (703581423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40c2da381c1e37a62f4aca09e10c5bdddc17c4cd9588f3f9fcefb81d618865f9`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:16 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:16 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:16 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:16 GMT
ARG TARGETARCH=arm64
# Tue, 15 Dec 2026 20:26:16 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:24 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:17 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:17 GMT
ENV ODOO_VERSION=19.0
# Tue, 15 Dec 2026 20:29:17 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:17 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Tue, 15 Dec 2026 20:30:55 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:56 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:56 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:56 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:56 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:56 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:56 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d900993c3e94523f90890cad72b1ebdd1480c335f067b81821068bea89b749e`  
		Last Modified: Tue, 15 Dec 2026 20:32:53 GMT  
		Size: 239.7 MB (239687768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d508687171161491f6652bd8747c5017bd571c9f1e323a490505c3adaef2441`  
		Last Modified: Tue, 15 Dec 2026 20:32:44 GMT  
		Size: 14.2 MB (14206945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44117aac254577f229f87383a85b46e16677fcc4ee5f1b2794e2be9f824d363d`  
		Last Modified: Tue, 15 Dec 2026 20:32:43 GMT  
		Size: 883.5 KB (883490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1574e3b9b2df560b8ea9748074c42387324a452ced844514a76114fcde23b65e`  
		Last Modified: Tue, 15 Dec 2026 20:32:56 GMT  
		Size: 419.8 MB (419836099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdb44ef97b3b4caf0ac789f0a8af3753bd751f699e78ab4965887a3f33cba7b9`  
		Last Modified: Tue, 15 Dec 2026 20:32:44 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9acfa59d5a64c36be235dbde239aea5ce3dbb8ff9d8087018b15ec64c08a2e6a`  
		Last Modified: Tue, 15 Dec 2026 20:32:45 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2f0e6d4184ce899753102b3b6d250adb47d4e7f083bfaacad022ee898f0a54a`  
		Last Modified: Tue, 15 Dec 2026 20:32:46 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0894ab89d5b0da0d5967beca6f0fbb4b0bb67a63b6442a7953e9a9cf30800c90`  
		Last Modified: Tue, 15 Dec 2026 20:32:47 GMT  
		Size: 873.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:7657660436f047a6aa83b7949fa585cec403cf1624c227b242c0cdabcf2133b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.2 MB (53154545 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e279c8dafa2de7159b3cb1445ca8279a4c5c53bdb967e9db45704a25fe515b6`

```dockerfile
```

-	Layers:
	-	`sha256:ce9bae73ea8a0dde5000d3479d8ff2df7ea95a0c776a84b52aede513e5a21e99`  
		Last Modified: Tue, 15 Dec 2026 20:32:47 GMT  
		Size: 53.1 MB (53127196 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:88c14891f1d7c17979b0040abf8848e28fabf74b8bee80125b9e7d1a4abca216`  
		Last Modified: Tue, 15 Dec 2026 20:32:43 GMT  
		Size: 27.3 KB (27349 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20`

```console
$ docker pull odoo@sha256:c02885c341cbe30fdd9d7e9da8c090d4d9c4d1fcf00d4d9d3a8365315442b22e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:20` - linux; amd64

```console
$ docker pull odoo@sha256:689445fd15ab5238b7a5364c928c99a3bcbfb52dde3159df3a387c89d246140c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **818.8 MB (818777062 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bff264176bdaf1238bcc104365f13b90f5db5e570da77a1a7b415ac28364e024`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:00 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:00 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:00 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:00 GMT
ARG TARGETARCH=amd64
# Tue, 15 Dec 2026 20:26:00 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:10 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:10 GMT
ENV ODOO_VERSION=20.0
# Tue, 15 Dec 2026 20:29:10 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:10 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Tue, 15 Dec 2026 20:30:43 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:44 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:44 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:44 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:44 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:281ed1a01c8ec8602b6510420c6c8fa36d7740c7bc41b34e11d272c731eda4e4`  
		Last Modified: Tue, 15 Dec 2026 20:32:45 GMT  
		Size: 242.4 MB (242428803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92eeea4719cb0e19c860b28bfb02e4be82365debf40594a52c710745315348d7`  
		Last Modified: Tue, 15 Dec 2026 20:32:29 GMT  
		Size: 14.2 MB (14228712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c9c8955a8a2d77ac0232bf5f39d5455c7075335431b3fbca3d61b395fbbcd3`  
		Last Modified: Tue, 15 Dec 2026 20:32:27 GMT  
		Size: 883.3 KB (883312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49830b32976214f47272120af1df5cdf8d8c43f19f5cf537288fc6fc041d5c9b`  
		Last Modified: Tue, 15 Dec 2026 20:32:54 GMT  
		Size: 531.4 MB (531439648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8edb00b4c797df322979891375befc721d6c3d359e6532b07dcacf3621adf50`  
		Last Modified: Tue, 15 Dec 2026 20:32:29 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c26b484990a6e7439f83e19a61e4f8bcd25d509c5a404f6733b4d661d2a4c3`  
		Last Modified: Tue, 15 Dec 2026 20:32:30 GMT  
		Size: 565.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:188648fd2d150cb0948efb62425c3a1ec652ac2a2cb53ff4a45c801cab74420f`  
		Last Modified: Tue, 15 Dec 2026 20:32:30 GMT  
		Size: 605.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a875e9f69d5d71cab979a9443a0bef6d464b75d1651848bc8ecf82c1cca249a4`  
		Last Modified: Tue, 15 Dec 2026 20:32:32 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:b6d7341bf7f21b80db655183bf7271c33d399869f72edef0347110b4eabe6da1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.5 MB (56533064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87c962f4160e1c9b6879abe8fbc8ae992d6da8e84fc505d2abf9ee0457c978ab`

```dockerfile
```

-	Layers:
	-	`sha256:c782b933932e4d10679a53347c3fea860c2ae744ada944436548714ebdf49abf`  
		Last Modified: Tue, 15 Dec 2026 20:32:32 GMT  
		Size: 56.5 MB (56505573 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aae4852e1a9b73962002cc613420ce0cdf9a4e380c44131215d49ce6632bd3ab`  
		Last Modified: Tue, 15 Dec 2026 20:32:27 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:c274b83f6cf7b3bdae03d5ca88f52fde24e7cd9010b7ecc7a9d847d17585e3df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **815.0 MB (815039121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f84118f45712082db9c3c566267460940f8ff7491e5113a9dd9c55e3a323d27`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:16 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:16 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:16 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:16 GMT
ARG TARGETARCH=arm64
# Tue, 15 Dec 2026 20:26:16 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:25 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:21 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:21 GMT
ENV ODOO_VERSION=20.0
# Tue, 15 Dec 2026 20:29:21 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:21 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Tue, 15 Dec 2026 20:31:01 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:31:02 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:31:02 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:31:02 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
USER odoo
# Tue, 15 Dec 2026 20:31:02 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:31:02 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71db60794d81f09733c0db7673dab4c1533cbc3c64e7ebbd2d4dda3864f72baf`  
		Last Modified: Tue, 15 Dec 2026 20:33:34 GMT  
		Size: 239.7 MB (239688041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3df6f4b5535e3164861540d8fac1b412e478fb2143021a5893bf05981e2c9eb`  
		Last Modified: Tue, 15 Dec 2026 20:33:25 GMT  
		Size: 14.2 MB (14206893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ae4069bdade417b99aa1c8ba3cb1d57978969a0280d9f12a026bf28a22a7a0`  
		Last Modified: Tue, 15 Dec 2026 20:33:24 GMT  
		Size: 883.6 KB (883558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7038aeea128093d70dde4d95ad9387457b3126ec3f089745d45b4f880d9cb761`  
		Last Modified: Tue, 15 Dec 2026 20:33:40 GMT  
		Size: 531.3 MB (531293486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4a5e242ce57ec864d8bcb99a59f0e7c1a8efb6fa03ac5533c3458effa55ce89`  
		Last Modified: Tue, 15 Dec 2026 20:33:25 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ab316f09947dc0338669374d755d9a1026a224f27379fd2f7ada2502b5240e1`  
		Last Modified: Tue, 15 Dec 2026 20:33:26 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d58c5ed5166397595d955ed99a58db96c1419bd288946042a11beccf25446581`  
		Last Modified: Tue, 15 Dec 2026 20:33:26 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e227b24859ed1a9fb9c58be861e14fcc925fc7eeb85d1790bdd400eda0ee671a`  
		Last Modified: Tue, 15 Dec 2026 20:33:28 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:b35f9fb11ec6b60cd3e34ec8f37ff0d09b8f53071a1165f5a00b2211717ca7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.5 MB (56540512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e09f9099a03657de1075aab0665ee0ba57ac9a1819e07183dd668f712b25920`

```dockerfile
```

-	Layers:
	-	`sha256:b709097b43e40dd82454387467df4ba6766fb8842d898a10215984ad0f59ed4f`  
		Last Modified: Tue, 15 Dec 2026 20:33:27 GMT  
		Size: 56.5 MB (56512857 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ae293e144620045a92977272e903daffd195158440ab09c9e8f009a5be4367a`  
		Last Modified: Tue, 15 Dec 2026 20:33:24 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20` - linux; ppc64le

```console
$ docker pull odoo@sha256:025c404fcacdade7d80f7515e642a200d682ff3b209c801832014689e120113d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **830.1 MB (830066936 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:255db64b73d7e91d8c51460f7f077e9333ea02fabf5b0ed72fd8f79683f03f53`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:54:55 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:54:55 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:54:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:54:55 GMT
ARG TARGETARCH=ppc64le
# Wed, 02 Dec 2026 05:54:55 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:55:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
ENV ODOO_VERSION=20.0
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_RELEASE=20261203
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
# Thu, 03 Dec 2026 23:47:33 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:47:35 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:47:35 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:47:36 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:47:36 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:47:36 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:47:36 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:47:36 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:47:36 GMT
USER odoo
# Thu, 03 Dec 2026 23:47:36 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:47:36 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ee226150282f106cb57cc66332332871c7190eb02e5c636033b1765d57e7c38`  
		Last Modified: Wed, 02 Dec 2026 06:05:03 GMT  
		Size: 252.1 MB (252080538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d0fcb343768385e89d0a44670da6bf2e1733c839256c1d1087e3b6d3b3f97b5`  
		Last Modified: Wed, 02 Dec 2026 06:04:54 GMT  
		Size: 14.8 MB (14765182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d47a1f53d8fb5fc6eee2dd96de8e7f17ed5878a7df3be248685013c9fc7a13f6`  
		Last Modified: Wed, 02 Dec 2026 06:04:52 GMT  
		Size: 883.2 KB (883163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:237f1ab72a0e271628af2d7e75736363f1bc8ad8d493f77fd4fa342b32f643b9`  
		Last Modified: Thu, 03 Dec 2026 23:52:51 GMT  
		Size: 527.9 MB (527925498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27a1129a26fffff3759c7ce929acba9b675e1f0d79ba97e275efab01e76599a8`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7152e3d9dd4b8801d69085b2dce6c78b10aea613ddb420786caab4080831af8a`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 565.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77e4b5ec8304bb39500578fb3bc9af4242d5aedfe9855fd7d23bd630691ddf88`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76a24694241a89d43ace59427400c10c3f3b5854cebf758ea9844d28e7ee81fe`  
		Last Modified: Thu, 03 Dec 2026 23:52:40 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:b410ae749b27e6bfdff9025306f027bdd055cd17afb4d00d088e753f4494c55e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.0 MB (55978096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5bddca6d3c4c3c1088082f2f00b2125ef6452dcfae672d28bd9b27b6c433d69a`

```dockerfile
```

-	Layers:
	-	`sha256:01425fcd9dac78df755b6d1d37835b2985babb271bc42e75988cb154053efe43`  
		Last Modified: Thu, 03 Dec 2026 23:52:42 GMT  
		Size: 56.0 MB (55950543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:853384d32bfd2972a1f930bb79d9150cc385434e55abfe5cf1a933b0890397df`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20.0`

```console
$ docker pull odoo@sha256:c02885c341cbe30fdd9d7e9da8c090d4d9c4d1fcf00d4d9d3a8365315442b22e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:20.0` - linux; amd64

```console
$ docker pull odoo@sha256:689445fd15ab5238b7a5364c928c99a3bcbfb52dde3159df3a387c89d246140c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **818.8 MB (818777062 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bff264176bdaf1238bcc104365f13b90f5db5e570da77a1a7b415ac28364e024`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:00 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:00 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:00 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:00 GMT
ARG TARGETARCH=amd64
# Tue, 15 Dec 2026 20:26:00 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:10 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:10 GMT
ENV ODOO_VERSION=20.0
# Tue, 15 Dec 2026 20:29:10 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:10 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Tue, 15 Dec 2026 20:30:43 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:44 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:44 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:44 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:44 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:281ed1a01c8ec8602b6510420c6c8fa36d7740c7bc41b34e11d272c731eda4e4`  
		Last Modified: Tue, 15 Dec 2026 20:32:45 GMT  
		Size: 242.4 MB (242428803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92eeea4719cb0e19c860b28bfb02e4be82365debf40594a52c710745315348d7`  
		Last Modified: Tue, 15 Dec 2026 20:32:29 GMT  
		Size: 14.2 MB (14228712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c9c8955a8a2d77ac0232bf5f39d5455c7075335431b3fbca3d61b395fbbcd3`  
		Last Modified: Tue, 15 Dec 2026 20:32:27 GMT  
		Size: 883.3 KB (883312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49830b32976214f47272120af1df5cdf8d8c43f19f5cf537288fc6fc041d5c9b`  
		Last Modified: Tue, 15 Dec 2026 20:32:54 GMT  
		Size: 531.4 MB (531439648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8edb00b4c797df322979891375befc721d6c3d359e6532b07dcacf3621adf50`  
		Last Modified: Tue, 15 Dec 2026 20:32:29 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c26b484990a6e7439f83e19a61e4f8bcd25d509c5a404f6733b4d661d2a4c3`  
		Last Modified: Tue, 15 Dec 2026 20:32:30 GMT  
		Size: 565.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:188648fd2d150cb0948efb62425c3a1ec652ac2a2cb53ff4a45c801cab74420f`  
		Last Modified: Tue, 15 Dec 2026 20:32:30 GMT  
		Size: 605.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a875e9f69d5d71cab979a9443a0bef6d464b75d1651848bc8ecf82c1cca249a4`  
		Last Modified: Tue, 15 Dec 2026 20:32:32 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:b6d7341bf7f21b80db655183bf7271c33d399869f72edef0347110b4eabe6da1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.5 MB (56533064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87c962f4160e1c9b6879abe8fbc8ae992d6da8e84fc505d2abf9ee0457c978ab`

```dockerfile
```

-	Layers:
	-	`sha256:c782b933932e4d10679a53347c3fea860c2ae744ada944436548714ebdf49abf`  
		Last Modified: Tue, 15 Dec 2026 20:32:32 GMT  
		Size: 56.5 MB (56505573 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aae4852e1a9b73962002cc613420ce0cdf9a4e380c44131215d49ce6632bd3ab`  
		Last Modified: Tue, 15 Dec 2026 20:32:27 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:c274b83f6cf7b3bdae03d5ca88f52fde24e7cd9010b7ecc7a9d847d17585e3df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **815.0 MB (815039121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f84118f45712082db9c3c566267460940f8ff7491e5113a9dd9c55e3a323d27`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:16 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:16 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:16 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:16 GMT
ARG TARGETARCH=arm64
# Tue, 15 Dec 2026 20:26:16 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:25 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:21 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:21 GMT
ENV ODOO_VERSION=20.0
# Tue, 15 Dec 2026 20:29:21 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:21 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Tue, 15 Dec 2026 20:31:01 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:31:02 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:31:02 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:31:02 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
USER odoo
# Tue, 15 Dec 2026 20:31:02 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:31:02 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71db60794d81f09733c0db7673dab4c1533cbc3c64e7ebbd2d4dda3864f72baf`  
		Last Modified: Tue, 15 Dec 2026 20:33:34 GMT  
		Size: 239.7 MB (239688041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3df6f4b5535e3164861540d8fac1b412e478fb2143021a5893bf05981e2c9eb`  
		Last Modified: Tue, 15 Dec 2026 20:33:25 GMT  
		Size: 14.2 MB (14206893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ae4069bdade417b99aa1c8ba3cb1d57978969a0280d9f12a026bf28a22a7a0`  
		Last Modified: Tue, 15 Dec 2026 20:33:24 GMT  
		Size: 883.6 KB (883558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7038aeea128093d70dde4d95ad9387457b3126ec3f089745d45b4f880d9cb761`  
		Last Modified: Tue, 15 Dec 2026 20:33:40 GMT  
		Size: 531.3 MB (531293486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4a5e242ce57ec864d8bcb99a59f0e7c1a8efb6fa03ac5533c3458effa55ce89`  
		Last Modified: Tue, 15 Dec 2026 20:33:25 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ab316f09947dc0338669374d755d9a1026a224f27379fd2f7ada2502b5240e1`  
		Last Modified: Tue, 15 Dec 2026 20:33:26 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d58c5ed5166397595d955ed99a58db96c1419bd288946042a11beccf25446581`  
		Last Modified: Tue, 15 Dec 2026 20:33:26 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e227b24859ed1a9fb9c58be861e14fcc925fc7eeb85d1790bdd400eda0ee671a`  
		Last Modified: Tue, 15 Dec 2026 20:33:28 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:b35f9fb11ec6b60cd3e34ec8f37ff0d09b8f53071a1165f5a00b2211717ca7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.5 MB (56540512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e09f9099a03657de1075aab0665ee0ba57ac9a1819e07183dd668f712b25920`

```dockerfile
```

-	Layers:
	-	`sha256:b709097b43e40dd82454387467df4ba6766fb8842d898a10215984ad0f59ed4f`  
		Last Modified: Tue, 15 Dec 2026 20:33:27 GMT  
		Size: 56.5 MB (56512857 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ae293e144620045a92977272e903daffd195158440ab09c9e8f009a5be4367a`  
		Last Modified: Tue, 15 Dec 2026 20:33:24 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0` - linux; ppc64le

```console
$ docker pull odoo@sha256:025c404fcacdade7d80f7515e642a200d682ff3b209c801832014689e120113d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **830.1 MB (830066936 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:255db64b73d7e91d8c51460f7f077e9333ea02fabf5b0ed72fd8f79683f03f53`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:54:55 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:54:55 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:54:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:54:55 GMT
ARG TARGETARCH=ppc64le
# Wed, 02 Dec 2026 05:54:55 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:55:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
ENV ODOO_VERSION=20.0
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_RELEASE=20261203
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
# Thu, 03 Dec 2026 23:47:33 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:47:35 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:47:35 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:47:36 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:47:36 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:47:36 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:47:36 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:47:36 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:47:36 GMT
USER odoo
# Thu, 03 Dec 2026 23:47:36 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:47:36 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ee226150282f106cb57cc66332332871c7190eb02e5c636033b1765d57e7c38`  
		Last Modified: Wed, 02 Dec 2026 06:05:03 GMT  
		Size: 252.1 MB (252080538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d0fcb343768385e89d0a44670da6bf2e1733c839256c1d1087e3b6d3b3f97b5`  
		Last Modified: Wed, 02 Dec 2026 06:04:54 GMT  
		Size: 14.8 MB (14765182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d47a1f53d8fb5fc6eee2dd96de8e7f17ed5878a7df3be248685013c9fc7a13f6`  
		Last Modified: Wed, 02 Dec 2026 06:04:52 GMT  
		Size: 883.2 KB (883163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:237f1ab72a0e271628af2d7e75736363f1bc8ad8d493f77fd4fa342b32f643b9`  
		Last Modified: Thu, 03 Dec 2026 23:52:51 GMT  
		Size: 527.9 MB (527925498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27a1129a26fffff3759c7ce929acba9b675e1f0d79ba97e275efab01e76599a8`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7152e3d9dd4b8801d69085b2dce6c78b10aea613ddb420786caab4080831af8a`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 565.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77e4b5ec8304bb39500578fb3bc9af4242d5aedfe9855fd7d23bd630691ddf88`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76a24694241a89d43ace59427400c10c3f3b5854cebf758ea9844d28e7ee81fe`  
		Last Modified: Thu, 03 Dec 2026 23:52:40 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:b410ae749b27e6bfdff9025306f027bdd055cd17afb4d00d088e753f4494c55e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.0 MB (55978096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5bddca6d3c4c3c1088082f2f00b2125ef6452dcfae672d28bd9b27b6c433d69a`

```dockerfile
```

-	Layers:
	-	`sha256:01425fcd9dac78df755b6d1d37835b2985babb271bc42e75988cb154053efe43`  
		Last Modified: Thu, 03 Dec 2026 23:52:42 GMT  
		Size: 56.0 MB (55950543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:853384d32bfd2972a1f930bb79d9150cc385434e55abfe5cf1a933b0890397df`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20.0-20261215`

```console
$ docker pull odoo@sha256:fad93e4292c4e096c2920af055199e61dba1d2e0201af097941f0a4f49e43cbf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `odoo:20.0-20261215` - linux; amd64

```console
$ docker pull odoo@sha256:689445fd15ab5238b7a5364c928c99a3bcbfb52dde3159df3a387c89d246140c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **818.8 MB (818777062 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bff264176bdaf1238bcc104365f13b90f5db5e570da77a1a7b415ac28364e024`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:00 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:00 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:00 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:00 GMT
ARG TARGETARCH=amd64
# Tue, 15 Dec 2026 20:26:00 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:10 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:10 GMT
ENV ODOO_VERSION=20.0
# Tue, 15 Dec 2026 20:29:10 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:10 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Tue, 15 Dec 2026 20:30:43 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:44 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:44 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:44 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:44 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:281ed1a01c8ec8602b6510420c6c8fa36d7740c7bc41b34e11d272c731eda4e4`  
		Last Modified: Tue, 15 Dec 2026 20:32:45 GMT  
		Size: 242.4 MB (242428803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92eeea4719cb0e19c860b28bfb02e4be82365debf40594a52c710745315348d7`  
		Last Modified: Tue, 15 Dec 2026 20:32:29 GMT  
		Size: 14.2 MB (14228712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c9c8955a8a2d77ac0232bf5f39d5455c7075335431b3fbca3d61b395fbbcd3`  
		Last Modified: Tue, 15 Dec 2026 20:32:27 GMT  
		Size: 883.3 KB (883312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49830b32976214f47272120af1df5cdf8d8c43f19f5cf537288fc6fc041d5c9b`  
		Last Modified: Tue, 15 Dec 2026 20:32:54 GMT  
		Size: 531.4 MB (531439648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8edb00b4c797df322979891375befc721d6c3d359e6532b07dcacf3621adf50`  
		Last Modified: Tue, 15 Dec 2026 20:32:29 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c26b484990a6e7439f83e19a61e4f8bcd25d509c5a404f6733b4d661d2a4c3`  
		Last Modified: Tue, 15 Dec 2026 20:32:30 GMT  
		Size: 565.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:188648fd2d150cb0948efb62425c3a1ec652ac2a2cb53ff4a45c801cab74420f`  
		Last Modified: Tue, 15 Dec 2026 20:32:30 GMT  
		Size: 605.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a875e9f69d5d71cab979a9443a0bef6d464b75d1651848bc8ecf82c1cca249a4`  
		Last Modified: Tue, 15 Dec 2026 20:32:32 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:b6d7341bf7f21b80db655183bf7271c33d399869f72edef0347110b4eabe6da1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.5 MB (56533064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87c962f4160e1c9b6879abe8fbc8ae992d6da8e84fc505d2abf9ee0457c978ab`

```dockerfile
```

-	Layers:
	-	`sha256:c782b933932e4d10679a53347c3fea860c2ae744ada944436548714ebdf49abf`  
		Last Modified: Tue, 15 Dec 2026 20:32:32 GMT  
		Size: 56.5 MB (56505573 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aae4852e1a9b73962002cc613420ce0cdf9a4e380c44131215d49ce6632bd3ab`  
		Last Modified: Tue, 15 Dec 2026 20:32:27 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0-20261215` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:c274b83f6cf7b3bdae03d5ca88f52fde24e7cd9010b7ecc7a9d847d17585e3df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **815.0 MB (815039121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f84118f45712082db9c3c566267460940f8ff7491e5113a9dd9c55e3a323d27`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:16 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:16 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:16 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:16 GMT
ARG TARGETARCH=arm64
# Tue, 15 Dec 2026 20:26:16 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:25 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:21 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:21 GMT
ENV ODOO_VERSION=20.0
# Tue, 15 Dec 2026 20:29:21 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:21 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Tue, 15 Dec 2026 20:31:01 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:31:02 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:31:02 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:31:02 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
USER odoo
# Tue, 15 Dec 2026 20:31:02 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:31:02 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71db60794d81f09733c0db7673dab4c1533cbc3c64e7ebbd2d4dda3864f72baf`  
		Last Modified: Tue, 15 Dec 2026 20:33:34 GMT  
		Size: 239.7 MB (239688041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3df6f4b5535e3164861540d8fac1b412e478fb2143021a5893bf05981e2c9eb`  
		Last Modified: Tue, 15 Dec 2026 20:33:25 GMT  
		Size: 14.2 MB (14206893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ae4069bdade417b99aa1c8ba3cb1d57978969a0280d9f12a026bf28a22a7a0`  
		Last Modified: Tue, 15 Dec 2026 20:33:24 GMT  
		Size: 883.6 KB (883558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7038aeea128093d70dde4d95ad9387457b3126ec3f089745d45b4f880d9cb761`  
		Last Modified: Tue, 15 Dec 2026 20:33:40 GMT  
		Size: 531.3 MB (531293486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4a5e242ce57ec864d8bcb99a59f0e7c1a8efb6fa03ac5533c3458effa55ce89`  
		Last Modified: Tue, 15 Dec 2026 20:33:25 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ab316f09947dc0338669374d755d9a1026a224f27379fd2f7ada2502b5240e1`  
		Last Modified: Tue, 15 Dec 2026 20:33:26 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d58c5ed5166397595d955ed99a58db96c1419bd288946042a11beccf25446581`  
		Last Modified: Tue, 15 Dec 2026 20:33:26 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e227b24859ed1a9fb9c58be861e14fcc925fc7eeb85d1790bdd400eda0ee671a`  
		Last Modified: Tue, 15 Dec 2026 20:33:28 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:b35f9fb11ec6b60cd3e34ec8f37ff0d09b8f53071a1165f5a00b2211717ca7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.5 MB (56540512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e09f9099a03657de1075aab0665ee0ba57ac9a1819e07183dd668f712b25920`

```dockerfile
```

-	Layers:
	-	`sha256:b709097b43e40dd82454387467df4ba6766fb8842d898a10215984ad0f59ed4f`  
		Last Modified: Tue, 15 Dec 2026 20:33:27 GMT  
		Size: 56.5 MB (56512857 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ae293e144620045a92977272e903daffd195158440ab09c9e8f009a5be4367a`  
		Last Modified: Tue, 15 Dec 2026 20:33:24 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:latest`

```console
$ docker pull odoo@sha256:c02885c341cbe30fdd9d7e9da8c090d4d9c4d1fcf00d4d9d3a8365315442b22e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:latest` - linux; amd64

```console
$ docker pull odoo@sha256:689445fd15ab5238b7a5364c928c99a3bcbfb52dde3159df3a387c89d246140c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **818.8 MB (818777062 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bff264176bdaf1238bcc104365f13b90f5db5e570da77a1a7b415ac28364e024`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:00 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:00 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:00 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:00 GMT
ARG TARGETARCH=amd64
# Tue, 15 Dec 2026 20:26:00 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:10 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:10 GMT
ENV ODOO_VERSION=20.0
# Tue, 15 Dec 2026 20:29:10 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:10 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Tue, 15 Dec 2026 20:30:43 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:30:44 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:30:44 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:30:44 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:30:44 GMT
USER odoo
# Tue, 15 Dec 2026 20:30:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:30:44 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:281ed1a01c8ec8602b6510420c6c8fa36d7740c7bc41b34e11d272c731eda4e4`  
		Last Modified: Tue, 15 Dec 2026 20:32:45 GMT  
		Size: 242.4 MB (242428803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92eeea4719cb0e19c860b28bfb02e4be82365debf40594a52c710745315348d7`  
		Last Modified: Tue, 15 Dec 2026 20:32:29 GMT  
		Size: 14.2 MB (14228712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c9c8955a8a2d77ac0232bf5f39d5455c7075335431b3fbca3d61b395fbbcd3`  
		Last Modified: Tue, 15 Dec 2026 20:32:27 GMT  
		Size: 883.3 KB (883312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49830b32976214f47272120af1df5cdf8d8c43f19f5cf537288fc6fc041d5c9b`  
		Last Modified: Tue, 15 Dec 2026 20:32:54 GMT  
		Size: 531.4 MB (531439648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8edb00b4c797df322979891375befc721d6c3d359e6532b07dcacf3621adf50`  
		Last Modified: Tue, 15 Dec 2026 20:32:29 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c26b484990a6e7439f83e19a61e4f8bcd25d509c5a404f6733b4d661d2a4c3`  
		Last Modified: Tue, 15 Dec 2026 20:32:30 GMT  
		Size: 565.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:188648fd2d150cb0948efb62425c3a1ec652ac2a2cb53ff4a45c801cab74420f`  
		Last Modified: Tue, 15 Dec 2026 20:32:30 GMT  
		Size: 605.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a875e9f69d5d71cab979a9443a0bef6d464b75d1651848bc8ecf82c1cca249a4`  
		Last Modified: Tue, 15 Dec 2026 20:32:32 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:b6d7341bf7f21b80db655183bf7271c33d399869f72edef0347110b4eabe6da1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.5 MB (56533064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87c962f4160e1c9b6879abe8fbc8ae992d6da8e84fc505d2abf9ee0457c978ab`

```dockerfile
```

-	Layers:
	-	`sha256:c782b933932e4d10679a53347c3fea860c2ae744ada944436548714ebdf49abf`  
		Last Modified: Tue, 15 Dec 2026 20:32:32 GMT  
		Size: 56.5 MB (56505573 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aae4852e1a9b73962002cc613420ce0cdf9a4e380c44131215d49ce6632bd3ab`  
		Last Modified: Tue, 15 Dec 2026 20:32:27 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:latest` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:c274b83f6cf7b3bdae03d5ca88f52fde24e7cd9010b7ecc7a9d847d17585e3df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **815.0 MB (815039121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f84118f45712082db9c3c566267460940f8ff7491e5113a9dd9c55e3a323d27`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 20:26:16 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 20:26:16 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 20:26:16 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 20:26:16 GMT
ARG TARGETARCH=arm64
# Tue, 15 Dec 2026 20:26:16 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 20:26:25 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:21 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 20:29:21 GMT
ENV ODOO_VERSION=20.0
# Tue, 15 Dec 2026 20:29:21 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 20:29:21 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Tue, 15 Dec 2026 20:31:01 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 20:31:02 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 20:31:02 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 20:31:02 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 20:31:02 GMT
USER odoo
# Tue, 15 Dec 2026 20:31:02 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 20:31:02 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71db60794d81f09733c0db7673dab4c1533cbc3c64e7ebbd2d4dda3864f72baf`  
		Last Modified: Tue, 15 Dec 2026 20:33:34 GMT  
		Size: 239.7 MB (239688041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3df6f4b5535e3164861540d8fac1b412e478fb2143021a5893bf05981e2c9eb`  
		Last Modified: Tue, 15 Dec 2026 20:33:25 GMT  
		Size: 14.2 MB (14206893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ae4069bdade417b99aa1c8ba3cb1d57978969a0280d9f12a026bf28a22a7a0`  
		Last Modified: Tue, 15 Dec 2026 20:33:24 GMT  
		Size: 883.6 KB (883558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7038aeea128093d70dde4d95ad9387457b3126ec3f089745d45b4f880d9cb761`  
		Last Modified: Tue, 15 Dec 2026 20:33:40 GMT  
		Size: 531.3 MB (531293486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4a5e242ce57ec864d8bcb99a59f0e7c1a8efb6fa03ac5533c3458effa55ce89`  
		Last Modified: Tue, 15 Dec 2026 20:33:25 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ab316f09947dc0338669374d755d9a1026a224f27379fd2f7ada2502b5240e1`  
		Last Modified: Tue, 15 Dec 2026 20:33:26 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d58c5ed5166397595d955ed99a58db96c1419bd288946042a11beccf25446581`  
		Last Modified: Tue, 15 Dec 2026 20:33:26 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e227b24859ed1a9fb9c58be861e14fcc925fc7eeb85d1790bdd400eda0ee671a`  
		Last Modified: Tue, 15 Dec 2026 20:33:28 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:b35f9fb11ec6b60cd3e34ec8f37ff0d09b8f53071a1165f5a00b2211717ca7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.5 MB (56540512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e09f9099a03657de1075aab0665ee0ba57ac9a1819e07183dd668f712b25920`

```dockerfile
```

-	Layers:
	-	`sha256:b709097b43e40dd82454387467df4ba6766fb8842d898a10215984ad0f59ed4f`  
		Last Modified: Tue, 15 Dec 2026 20:33:27 GMT  
		Size: 56.5 MB (56512857 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ae293e144620045a92977272e903daffd195158440ab09c9e8f009a5be4367a`  
		Last Modified: Tue, 15 Dec 2026 20:33:24 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:latest` - linux; ppc64le

```console
$ docker pull odoo@sha256:025c404fcacdade7d80f7515e642a200d682ff3b209c801832014689e120113d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **830.1 MB (830066936 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:255db64b73d7e91d8c51460f7f077e9333ea02fabf5b0ed72fd8f79683f03f53`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:54:55 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:54:55 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:54:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:54:55 GMT
ARG TARGETARCH=ppc64le
# Wed, 02 Dec 2026 05:54:55 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:55:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
ENV ODOO_VERSION=20.0
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_RELEASE=20261203
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
# Thu, 03 Dec 2026 23:47:33 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:47:35 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:47:35 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:47:36 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:47:36 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:47:36 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:47:36 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:47:36 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:47:36 GMT
USER odoo
# Thu, 03 Dec 2026 23:47:36 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:47:36 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ee226150282f106cb57cc66332332871c7190eb02e5c636033b1765d57e7c38`  
		Last Modified: Wed, 02 Dec 2026 06:05:03 GMT  
		Size: 252.1 MB (252080538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d0fcb343768385e89d0a44670da6bf2e1733c839256c1d1087e3b6d3b3f97b5`  
		Last Modified: Wed, 02 Dec 2026 06:04:54 GMT  
		Size: 14.8 MB (14765182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d47a1f53d8fb5fc6eee2dd96de8e7f17ed5878a7df3be248685013c9fc7a13f6`  
		Last Modified: Wed, 02 Dec 2026 06:04:52 GMT  
		Size: 883.2 KB (883163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:237f1ab72a0e271628af2d7e75736363f1bc8ad8d493f77fd4fa342b32f643b9`  
		Last Modified: Thu, 03 Dec 2026 23:52:51 GMT  
		Size: 527.9 MB (527925498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27a1129a26fffff3759c7ce929acba9b675e1f0d79ba97e275efab01e76599a8`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7152e3d9dd4b8801d69085b2dce6c78b10aea613ddb420786caab4080831af8a`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 565.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77e4b5ec8304bb39500578fb3bc9af4242d5aedfe9855fd7d23bd630691ddf88`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76a24694241a89d43ace59427400c10c3f3b5854cebf758ea9844d28e7ee81fe`  
		Last Modified: Thu, 03 Dec 2026 23:52:40 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:b410ae749b27e6bfdff9025306f027bdd055cd17afb4d00d088e753f4494c55e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.0 MB (55978096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5bddca6d3c4c3c1088082f2f00b2125ef6452dcfae672d28bd9b27b6c433d69a`

```dockerfile
```

-	Layers:
	-	`sha256:01425fcd9dac78df755b6d1d37835b2985babb271bc42e75988cb154053efe43`  
		Last Modified: Thu, 03 Dec 2026 23:52:42 GMT  
		Size: 56.0 MB (55950543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:853384d32bfd2972a1f930bb79d9150cc385434e55abfe5cf1a933b0890397df`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json
