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
$ docker pull odoo@sha256:b57d218723e2ad163b115dc2903ed9ffff1a3c7f00d76ed8f4fcbc319ab92a84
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
$ docker pull odoo@sha256:5537b87628756ef2c807018ac12cdeb785585a69d6a4d489d2998109bfa01dc6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **697.2 MB (697237176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:643673426f1d701481525c3efe885786ac21006e79867212ab63732c953e1fa0`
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
# Tue, 15 Dec 2026 21:57:58 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 21:57:58 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 21:57:58 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 21:57:58 GMT
ARG TARGETARCH=ppc64le
# Tue, 15 Dec 2026 21:57:58 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 21:58:10 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
ENV ODOO_VERSION=18.0
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Tue, 15 Dec 2026 22:12:44 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 22:12:46 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 22:12:46 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 22:12:47 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 22:12:47 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 22:12:47 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 22:12:47 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 22:12:48 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 22:12:48 GMT
USER odoo
# Tue, 15 Dec 2026 22:12:48 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 22:12:48 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18d664ed0f3bb6061341ae344a558acca16200dc6a4e78726f46d91848dfa014`  
		Last Modified: Tue, 15 Dec 2026 22:10:26 GMT  
		Size: 253.5 MB (253537709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c60badf98ea7c2a3bbf1e4c9220bd1a6b92ea2fce217f7f8082db5fe2a4238d4`  
		Last Modified: Tue, 15 Dec 2026 22:10:14 GMT  
		Size: 14.8 MB (14765328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:189f40794e6a807c84576175bbcc9200bf3e87a0ba7ca07997e9766fbf83d89a`  
		Last Modified: Tue, 15 Dec 2026 22:10:13 GMT  
		Size: 884.4 KB (884401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c00d9651f567427be7578572696a7dc532cda1f00d97dc13ce82184956255e73`  
		Last Modified: Tue, 15 Dec 2026 22:16:21 GMT  
		Size: 393.6 MB (393637158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1170612dcf3c60ad50159379ee4e82fed78c38e6a7dbb582414abe46cb73c364`  
		Last Modified: Tue, 15 Dec 2026 22:16:13 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65e43f3ad635cebe6576a8205ebf55963bf5ad341bcb5835486a4c87d44b1033`  
		Last Modified: Tue, 15 Dec 2026 22:16:12 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58229ac807b4e3c3b3653ae46ac4e95feae4ba0273ed46ad8806dcb3f33fca0d`  
		Last Modified: Tue, 15 Dec 2026 22:16:13 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e76518047776380b40f17dd21537c548b2bce3d81905df4a3ffb47aa81262ff9`  
		Last Modified: Tue, 15 Dec 2026 22:16:14 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:49eb5a58841f64ec468126c9a6edfb1d9b6be1b787fbb269dc107e7083b57af3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44112162 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9049020550c3b33869afe71223b2a09b5394dcf09227caec9562cd83cfdccab`

```dockerfile
```

-	Layers:
	-	`sha256:22748219adfc397451707085ac2f752eee5968b55af8dcbda3c76de95e627348`  
		Last Modified: Tue, 15 Dec 2026 22:16:15 GMT  
		Size: 44.1 MB (44084909 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d8c3d2ef649899953c5ca3f61e514eb093cc214036f1529c4240db43f9d879b`  
		Last Modified: Tue, 15 Dec 2026 22:16:12 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:18.0`

```console
$ docker pull odoo@sha256:b57d218723e2ad163b115dc2903ed9ffff1a3c7f00d76ed8f4fcbc319ab92a84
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
$ docker pull odoo@sha256:5537b87628756ef2c807018ac12cdeb785585a69d6a4d489d2998109bfa01dc6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **697.2 MB (697237176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:643673426f1d701481525c3efe885786ac21006e79867212ab63732c953e1fa0`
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
# Tue, 15 Dec 2026 21:57:58 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 21:57:58 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 21:57:58 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 21:57:58 GMT
ARG TARGETARCH=ppc64le
# Tue, 15 Dec 2026 21:57:58 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 21:58:10 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
ENV ODOO_VERSION=18.0
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Tue, 15 Dec 2026 22:12:44 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 22:12:46 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 22:12:46 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 22:12:47 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 22:12:47 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 22:12:47 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 22:12:47 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 22:12:48 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 22:12:48 GMT
USER odoo
# Tue, 15 Dec 2026 22:12:48 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 22:12:48 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18d664ed0f3bb6061341ae344a558acca16200dc6a4e78726f46d91848dfa014`  
		Last Modified: Tue, 15 Dec 2026 22:10:26 GMT  
		Size: 253.5 MB (253537709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c60badf98ea7c2a3bbf1e4c9220bd1a6b92ea2fce217f7f8082db5fe2a4238d4`  
		Last Modified: Tue, 15 Dec 2026 22:10:14 GMT  
		Size: 14.8 MB (14765328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:189f40794e6a807c84576175bbcc9200bf3e87a0ba7ca07997e9766fbf83d89a`  
		Last Modified: Tue, 15 Dec 2026 22:10:13 GMT  
		Size: 884.4 KB (884401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c00d9651f567427be7578572696a7dc532cda1f00d97dc13ce82184956255e73`  
		Last Modified: Tue, 15 Dec 2026 22:16:21 GMT  
		Size: 393.6 MB (393637158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1170612dcf3c60ad50159379ee4e82fed78c38e6a7dbb582414abe46cb73c364`  
		Last Modified: Tue, 15 Dec 2026 22:16:13 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65e43f3ad635cebe6576a8205ebf55963bf5ad341bcb5835486a4c87d44b1033`  
		Last Modified: Tue, 15 Dec 2026 22:16:12 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58229ac807b4e3c3b3653ae46ac4e95feae4ba0273ed46ad8806dcb3f33fca0d`  
		Last Modified: Tue, 15 Dec 2026 22:16:13 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e76518047776380b40f17dd21537c548b2bce3d81905df4a3ffb47aa81262ff9`  
		Last Modified: Tue, 15 Dec 2026 22:16:14 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:49eb5a58841f64ec468126c9a6edfb1d9b6be1b787fbb269dc107e7083b57af3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44112162 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9049020550c3b33869afe71223b2a09b5394dcf09227caec9562cd83cfdccab`

```dockerfile
```

-	Layers:
	-	`sha256:22748219adfc397451707085ac2f752eee5968b55af8dcbda3c76de95e627348`  
		Last Modified: Tue, 15 Dec 2026 22:16:15 GMT  
		Size: 44.1 MB (44084909 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d8c3d2ef649899953c5ca3f61e514eb093cc214036f1529c4240db43f9d879b`  
		Last Modified: Tue, 15 Dec 2026 22:16:12 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:18.0-20261215`

```console
$ docker pull odoo@sha256:b57d218723e2ad163b115dc2903ed9ffff1a3c7f00d76ed8f4fcbc319ab92a84
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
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

### `odoo:18.0-20261215` - linux; ppc64le

```console
$ docker pull odoo@sha256:5537b87628756ef2c807018ac12cdeb785585a69d6a4d489d2998109bfa01dc6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **697.2 MB (697237176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:643673426f1d701481525c3efe885786ac21006e79867212ab63732c953e1fa0`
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
# Tue, 15 Dec 2026 21:57:58 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 21:57:58 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 21:57:58 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 21:57:58 GMT
ARG TARGETARCH=ppc64le
# Tue, 15 Dec 2026 21:57:58 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 21:58:10 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
ENV ODOO_VERSION=18.0
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Tue, 15 Dec 2026 22:12:44 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 22:12:46 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 22:12:46 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 22:12:47 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 22:12:47 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 22:12:47 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 22:12:47 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 22:12:48 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 22:12:48 GMT
USER odoo
# Tue, 15 Dec 2026 22:12:48 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 22:12:48 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18d664ed0f3bb6061341ae344a558acca16200dc6a4e78726f46d91848dfa014`  
		Last Modified: Tue, 15 Dec 2026 22:10:26 GMT  
		Size: 253.5 MB (253537709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c60badf98ea7c2a3bbf1e4c9220bd1a6b92ea2fce217f7f8082db5fe2a4238d4`  
		Last Modified: Tue, 15 Dec 2026 22:10:14 GMT  
		Size: 14.8 MB (14765328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:189f40794e6a807c84576175bbcc9200bf3e87a0ba7ca07997e9766fbf83d89a`  
		Last Modified: Tue, 15 Dec 2026 22:10:13 GMT  
		Size: 884.4 KB (884401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c00d9651f567427be7578572696a7dc532cda1f00d97dc13ce82184956255e73`  
		Last Modified: Tue, 15 Dec 2026 22:16:21 GMT  
		Size: 393.6 MB (393637158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1170612dcf3c60ad50159379ee4e82fed78c38e6a7dbb582414abe46cb73c364`  
		Last Modified: Tue, 15 Dec 2026 22:16:13 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65e43f3ad635cebe6576a8205ebf55963bf5ad341bcb5835486a4c87d44b1033`  
		Last Modified: Tue, 15 Dec 2026 22:16:12 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58229ac807b4e3c3b3653ae46ac4e95feae4ba0273ed46ad8806dcb3f33fca0d`  
		Last Modified: Tue, 15 Dec 2026 22:16:13 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e76518047776380b40f17dd21537c548b2bce3d81905df4a3ffb47aa81262ff9`  
		Last Modified: Tue, 15 Dec 2026 22:16:14 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:49eb5a58841f64ec468126c9a6edfb1d9b6be1b787fbb269dc107e7083b57af3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44112162 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9049020550c3b33869afe71223b2a09b5394dcf09227caec9562cd83cfdccab`

```dockerfile
```

-	Layers:
	-	`sha256:22748219adfc397451707085ac2f752eee5968b55af8dcbda3c76de95e627348`  
		Last Modified: Tue, 15 Dec 2026 22:16:15 GMT  
		Size: 44.1 MB (44084909 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d8c3d2ef649899953c5ca3f61e514eb093cc214036f1529c4240db43f9d879b`  
		Last Modified: Tue, 15 Dec 2026 22:16:12 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19`

```console
$ docker pull odoo@sha256:a1c9aa32ce78bd747ec936d4ba00fdbaca0529065ab33b67320cf9b12209ed79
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
$ docker pull odoo@sha256:7c6556586b1662a59dc57eeedeaae36258c08dabe1a04ac46de4a6a201fb884c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **724.2 MB (724232032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:583b71b5ab859d54d4c0ceea674dee3cbece80835de60c114ec966ad46ddcd9d`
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
# Tue, 15 Dec 2026 21:57:58 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 21:57:58 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 21:57:58 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 21:57:58 GMT
ARG TARGETARCH=ppc64le
# Tue, 15 Dec 2026 21:57:58 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 21:58:10 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
ENV ODOO_VERSION=19.0
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Tue, 15 Dec 2026 22:05:05 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 22:05:07 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 22:05:08 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 22:05:08 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 22:05:08 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 22:05:08 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 22:05:08 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 22:05:09 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 22:05:09 GMT
USER odoo
# Tue, 15 Dec 2026 22:05:09 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 22:05:09 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18d664ed0f3bb6061341ae344a558acca16200dc6a4e78726f46d91848dfa014`  
		Last Modified: Tue, 15 Dec 2026 22:10:26 GMT  
		Size: 253.5 MB (253537709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c60badf98ea7c2a3bbf1e4c9220bd1a6b92ea2fce217f7f8082db5fe2a4238d4`  
		Last Modified: Tue, 15 Dec 2026 22:10:14 GMT  
		Size: 14.8 MB (14765328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:189f40794e6a807c84576175bbcc9200bf3e87a0ba7ca07997e9766fbf83d89a`  
		Last Modified: Tue, 15 Dec 2026 22:10:13 GMT  
		Size: 884.4 KB (884401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:539ef2b46e78d74caab78a411aee0425ecd34aaab29ae59bb0ebb22af6a51652`  
		Last Modified: Tue, 15 Dec 2026 22:10:29 GMT  
		Size: 420.6 MB (420632060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d2c3ae2a0c89c3f71538dd6797b929970e8587a43ba14ac6fd081e41eb0fb68`  
		Last Modified: Tue, 15 Dec 2026 22:10:15 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684b1198804ff8dc8def0fed25e9e59f69ced02905de19134fee9dd3a342f1d8`  
		Last Modified: Tue, 15 Dec 2026 22:10:16 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f394516a11a6c8fe45907bec273de3ef80d6bb8eb9a7f0a13c313d0b447a7fb4`  
		Last Modified: Tue, 15 Dec 2026 22:10:16 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2a1ae947dce7a5b9f9c466fe74a3a36d13b01801cf246a1861fb78de7613261`  
		Last Modified: Tue, 15 Dec 2026 22:10:18 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:effcd258ea4ee3ab87ec8dc3e7bfc798d2570e0020cf428cb04e5f0c439cd2f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.2 MB (53155540 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac47ae912510e54bbf2efe76edb4da6a229bb3332a49d52650ca7b78e1ea21b8`

```dockerfile
```

-	Layers:
	-	`sha256:953b5144a91b5e9e175c6b25c832610198643aae21dbe6ecb349b2bfd73aebfa`  
		Last Modified: Tue, 15 Dec 2026 22:10:17 GMT  
		Size: 53.1 MB (53128288 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af1efa853728d8472add09c9607ccc9bcf5152cbcb916231551c73a6136f0059`  
		Last Modified: Tue, 15 Dec 2026 22:10:13 GMT  
		Size: 27.3 KB (27252 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19.0`

```console
$ docker pull odoo@sha256:a1c9aa32ce78bd747ec936d4ba00fdbaca0529065ab33b67320cf9b12209ed79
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
$ docker pull odoo@sha256:7c6556586b1662a59dc57eeedeaae36258c08dabe1a04ac46de4a6a201fb884c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **724.2 MB (724232032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:583b71b5ab859d54d4c0ceea674dee3cbece80835de60c114ec966ad46ddcd9d`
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
# Tue, 15 Dec 2026 21:57:58 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 21:57:58 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 21:57:58 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 21:57:58 GMT
ARG TARGETARCH=ppc64le
# Tue, 15 Dec 2026 21:57:58 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 21:58:10 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
ENV ODOO_VERSION=19.0
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Tue, 15 Dec 2026 22:05:05 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 22:05:07 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 22:05:08 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 22:05:08 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 22:05:08 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 22:05:08 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 22:05:08 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 22:05:09 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 22:05:09 GMT
USER odoo
# Tue, 15 Dec 2026 22:05:09 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 22:05:09 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18d664ed0f3bb6061341ae344a558acca16200dc6a4e78726f46d91848dfa014`  
		Last Modified: Tue, 15 Dec 2026 22:10:26 GMT  
		Size: 253.5 MB (253537709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c60badf98ea7c2a3bbf1e4c9220bd1a6b92ea2fce217f7f8082db5fe2a4238d4`  
		Last Modified: Tue, 15 Dec 2026 22:10:14 GMT  
		Size: 14.8 MB (14765328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:189f40794e6a807c84576175bbcc9200bf3e87a0ba7ca07997e9766fbf83d89a`  
		Last Modified: Tue, 15 Dec 2026 22:10:13 GMT  
		Size: 884.4 KB (884401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:539ef2b46e78d74caab78a411aee0425ecd34aaab29ae59bb0ebb22af6a51652`  
		Last Modified: Tue, 15 Dec 2026 22:10:29 GMT  
		Size: 420.6 MB (420632060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d2c3ae2a0c89c3f71538dd6797b929970e8587a43ba14ac6fd081e41eb0fb68`  
		Last Modified: Tue, 15 Dec 2026 22:10:15 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684b1198804ff8dc8def0fed25e9e59f69ced02905de19134fee9dd3a342f1d8`  
		Last Modified: Tue, 15 Dec 2026 22:10:16 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f394516a11a6c8fe45907bec273de3ef80d6bb8eb9a7f0a13c313d0b447a7fb4`  
		Last Modified: Tue, 15 Dec 2026 22:10:16 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2a1ae947dce7a5b9f9c466fe74a3a36d13b01801cf246a1861fb78de7613261`  
		Last Modified: Tue, 15 Dec 2026 22:10:18 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:effcd258ea4ee3ab87ec8dc3e7bfc798d2570e0020cf428cb04e5f0c439cd2f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.2 MB (53155540 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac47ae912510e54bbf2efe76edb4da6a229bb3332a49d52650ca7b78e1ea21b8`

```dockerfile
```

-	Layers:
	-	`sha256:953b5144a91b5e9e175c6b25c832610198643aae21dbe6ecb349b2bfd73aebfa`  
		Last Modified: Tue, 15 Dec 2026 22:10:17 GMT  
		Size: 53.1 MB (53128288 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af1efa853728d8472add09c9607ccc9bcf5152cbcb916231551c73a6136f0059`  
		Last Modified: Tue, 15 Dec 2026 22:10:13 GMT  
		Size: 27.3 KB (27252 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19.0-20261215`

```console
$ docker pull odoo@sha256:a1c9aa32ce78bd747ec936d4ba00fdbaca0529065ab33b67320cf9b12209ed79
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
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

### `odoo:19.0-20261215` - linux; ppc64le

```console
$ docker pull odoo@sha256:7c6556586b1662a59dc57eeedeaae36258c08dabe1a04ac46de4a6a201fb884c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **724.2 MB (724232032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:583b71b5ab859d54d4c0ceea674dee3cbece80835de60c114ec966ad46ddcd9d`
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
# Tue, 15 Dec 2026 21:57:58 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 21:57:58 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 21:57:58 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 21:57:58 GMT
ARG TARGETARCH=ppc64le
# Tue, 15 Dec 2026 21:57:58 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 21:58:10 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
ENV ODOO_VERSION=19.0
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Tue, 15 Dec 2026 22:05:05 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 22:05:07 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 22:05:08 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 22:05:08 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 22:05:08 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 22:05:08 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 22:05:08 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 22:05:09 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 22:05:09 GMT
USER odoo
# Tue, 15 Dec 2026 22:05:09 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 22:05:09 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18d664ed0f3bb6061341ae344a558acca16200dc6a4e78726f46d91848dfa014`  
		Last Modified: Tue, 15 Dec 2026 22:10:26 GMT  
		Size: 253.5 MB (253537709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c60badf98ea7c2a3bbf1e4c9220bd1a6b92ea2fce217f7f8082db5fe2a4238d4`  
		Last Modified: Tue, 15 Dec 2026 22:10:14 GMT  
		Size: 14.8 MB (14765328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:189f40794e6a807c84576175bbcc9200bf3e87a0ba7ca07997e9766fbf83d89a`  
		Last Modified: Tue, 15 Dec 2026 22:10:13 GMT  
		Size: 884.4 KB (884401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:539ef2b46e78d74caab78a411aee0425ecd34aaab29ae59bb0ebb22af6a51652`  
		Last Modified: Tue, 15 Dec 2026 22:10:29 GMT  
		Size: 420.6 MB (420632060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d2c3ae2a0c89c3f71538dd6797b929970e8587a43ba14ac6fd081e41eb0fb68`  
		Last Modified: Tue, 15 Dec 2026 22:10:15 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684b1198804ff8dc8def0fed25e9e59f69ced02905de19134fee9dd3a342f1d8`  
		Last Modified: Tue, 15 Dec 2026 22:10:16 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f394516a11a6c8fe45907bec273de3ef80d6bb8eb9a7f0a13c313d0b447a7fb4`  
		Last Modified: Tue, 15 Dec 2026 22:10:16 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2a1ae947dce7a5b9f9c466fe74a3a36d13b01801cf246a1861fb78de7613261`  
		Last Modified: Tue, 15 Dec 2026 22:10:18 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:effcd258ea4ee3ab87ec8dc3e7bfc798d2570e0020cf428cb04e5f0c439cd2f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.2 MB (53155540 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac47ae912510e54bbf2efe76edb4da6a229bb3332a49d52650ca7b78e1ea21b8`

```dockerfile
```

-	Layers:
	-	`sha256:953b5144a91b5e9e175c6b25c832610198643aae21dbe6ecb349b2bfd73aebfa`  
		Last Modified: Tue, 15 Dec 2026 22:10:17 GMT  
		Size: 53.1 MB (53128288 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af1efa853728d8472add09c9607ccc9bcf5152cbcb916231551c73a6136f0059`  
		Last Modified: Tue, 15 Dec 2026 22:10:13 GMT  
		Size: 27.3 KB (27252 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20`

```console
$ docker pull odoo@sha256:8109e617439aa929910f10eca84a6e79de20c08f731989bee5f9820b76bb03d1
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
$ docker pull odoo@sha256:fd43aa3a612ad0a467de85d03b0f775f9a337ec9164a2e41f3bfe01cbd90cf42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **835.7 MB (835694134 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2294927befb535b965af94b7cb2aa0a7e1182f58a6e3debc81d542b44cff1aa7`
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
# Tue, 15 Dec 2026 21:57:58 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 21:57:58 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 21:57:58 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 21:57:58 GMT
ARG TARGETARCH=ppc64le
# Tue, 15 Dec 2026 21:57:58 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 21:58:10 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
ENV ODOO_VERSION=20.0
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Tue, 15 Dec 2026 22:05:19 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 22:05:21 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 22:05:21 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 22:05:22 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 22:05:22 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 22:05:22 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
USER odoo
# Tue, 15 Dec 2026 22:05:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 22:05:22 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18d664ed0f3bb6061341ae344a558acca16200dc6a4e78726f46d91848dfa014`  
		Last Modified: Tue, 15 Dec 2026 22:10:26 GMT  
		Size: 253.5 MB (253537709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c60badf98ea7c2a3bbf1e4c9220bd1a6b92ea2fce217f7f8082db5fe2a4238d4`  
		Last Modified: Tue, 15 Dec 2026 22:10:14 GMT  
		Size: 14.8 MB (14765328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:189f40794e6a807c84576175bbcc9200bf3e87a0ba7ca07997e9766fbf83d89a`  
		Last Modified: Tue, 15 Dec 2026 22:10:13 GMT  
		Size: 884.4 KB (884401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9653d0cc1fed670a04b7e2d202d1a06815b0543d93e81a3e0664f1d0bc30d251`  
		Last Modified: Tue, 15 Dec 2026 22:10:54 GMT  
		Size: 532.1 MB (532094139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d2c3ae2a0c89c3f71538dd6797b929970e8587a43ba14ac6fd081e41eb0fb68`  
		Last Modified: Tue, 15 Dec 2026 22:10:15 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1ce695f8e7935981099e57dd8156b10f7549c6a6737437ab6d5ec46569d8e37`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db2dcdb508e1abfe45c10ddac6abd068d79061ab38342bf8cf8111d749e946d3`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:174423e7c9a4fc146cc35cf17852cd9b53014c1174d8f3b74bb1ab306cb5b51b`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:9e3cbff4957db1a3766834279aa01ea59206920dfe7ba78c7fae909c2c61fb6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.5 MB (56541495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:19a96e866523c2ed7eebe2901f1e95cb9ad5733bcd27e5e9b10aef62274d5a23`

```dockerfile
```

-	Layers:
	-	`sha256:1b589f44326269a187e1c863a34a44ff2b3f84078499628c22b8391d8c1bf148`  
		Last Modified: Tue, 15 Dec 2026 22:10:45 GMT  
		Size: 56.5 MB (56513943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:66deae7ff860329d0707defd164607c147cbac1935881f5a4d0bff81037dd703`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 27.6 KB (27552 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20.0`

```console
$ docker pull odoo@sha256:8109e617439aa929910f10eca84a6e79de20c08f731989bee5f9820b76bb03d1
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
$ docker pull odoo@sha256:fd43aa3a612ad0a467de85d03b0f775f9a337ec9164a2e41f3bfe01cbd90cf42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **835.7 MB (835694134 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2294927befb535b965af94b7cb2aa0a7e1182f58a6e3debc81d542b44cff1aa7`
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
# Tue, 15 Dec 2026 21:57:58 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 21:57:58 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 21:57:58 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 21:57:58 GMT
ARG TARGETARCH=ppc64le
# Tue, 15 Dec 2026 21:57:58 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 21:58:10 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
ENV ODOO_VERSION=20.0
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Tue, 15 Dec 2026 22:05:19 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 22:05:21 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 22:05:21 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 22:05:22 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 22:05:22 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 22:05:22 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
USER odoo
# Tue, 15 Dec 2026 22:05:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 22:05:22 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18d664ed0f3bb6061341ae344a558acca16200dc6a4e78726f46d91848dfa014`  
		Last Modified: Tue, 15 Dec 2026 22:10:26 GMT  
		Size: 253.5 MB (253537709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c60badf98ea7c2a3bbf1e4c9220bd1a6b92ea2fce217f7f8082db5fe2a4238d4`  
		Last Modified: Tue, 15 Dec 2026 22:10:14 GMT  
		Size: 14.8 MB (14765328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:189f40794e6a807c84576175bbcc9200bf3e87a0ba7ca07997e9766fbf83d89a`  
		Last Modified: Tue, 15 Dec 2026 22:10:13 GMT  
		Size: 884.4 KB (884401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9653d0cc1fed670a04b7e2d202d1a06815b0543d93e81a3e0664f1d0bc30d251`  
		Last Modified: Tue, 15 Dec 2026 22:10:54 GMT  
		Size: 532.1 MB (532094139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d2c3ae2a0c89c3f71538dd6797b929970e8587a43ba14ac6fd081e41eb0fb68`  
		Last Modified: Tue, 15 Dec 2026 22:10:15 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1ce695f8e7935981099e57dd8156b10f7549c6a6737437ab6d5ec46569d8e37`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db2dcdb508e1abfe45c10ddac6abd068d79061ab38342bf8cf8111d749e946d3`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:174423e7c9a4fc146cc35cf17852cd9b53014c1174d8f3b74bb1ab306cb5b51b`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:9e3cbff4957db1a3766834279aa01ea59206920dfe7ba78c7fae909c2c61fb6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.5 MB (56541495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:19a96e866523c2ed7eebe2901f1e95cb9ad5733bcd27e5e9b10aef62274d5a23`

```dockerfile
```

-	Layers:
	-	`sha256:1b589f44326269a187e1c863a34a44ff2b3f84078499628c22b8391d8c1bf148`  
		Last Modified: Tue, 15 Dec 2026 22:10:45 GMT  
		Size: 56.5 MB (56513943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:66deae7ff860329d0707defd164607c147cbac1935881f5a4d0bff81037dd703`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 27.6 KB (27552 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20.0-20261215`

```console
$ docker pull odoo@sha256:8109e617439aa929910f10eca84a6e79de20c08f731989bee5f9820b76bb03d1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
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

### `odoo:20.0-20261215` - linux; ppc64le

```console
$ docker pull odoo@sha256:fd43aa3a612ad0a467de85d03b0f775f9a337ec9164a2e41f3bfe01cbd90cf42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **835.7 MB (835694134 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2294927befb535b965af94b7cb2aa0a7e1182f58a6e3debc81d542b44cff1aa7`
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
# Tue, 15 Dec 2026 21:57:58 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 21:57:58 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 21:57:58 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 21:57:58 GMT
ARG TARGETARCH=ppc64le
# Tue, 15 Dec 2026 21:57:58 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 21:58:10 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
ENV ODOO_VERSION=20.0
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Tue, 15 Dec 2026 22:05:19 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 22:05:21 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 22:05:21 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 22:05:22 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 22:05:22 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 22:05:22 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
USER odoo
# Tue, 15 Dec 2026 22:05:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 22:05:22 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18d664ed0f3bb6061341ae344a558acca16200dc6a4e78726f46d91848dfa014`  
		Last Modified: Tue, 15 Dec 2026 22:10:26 GMT  
		Size: 253.5 MB (253537709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c60badf98ea7c2a3bbf1e4c9220bd1a6b92ea2fce217f7f8082db5fe2a4238d4`  
		Last Modified: Tue, 15 Dec 2026 22:10:14 GMT  
		Size: 14.8 MB (14765328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:189f40794e6a807c84576175bbcc9200bf3e87a0ba7ca07997e9766fbf83d89a`  
		Last Modified: Tue, 15 Dec 2026 22:10:13 GMT  
		Size: 884.4 KB (884401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9653d0cc1fed670a04b7e2d202d1a06815b0543d93e81a3e0664f1d0bc30d251`  
		Last Modified: Tue, 15 Dec 2026 22:10:54 GMT  
		Size: 532.1 MB (532094139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d2c3ae2a0c89c3f71538dd6797b929970e8587a43ba14ac6fd081e41eb0fb68`  
		Last Modified: Tue, 15 Dec 2026 22:10:15 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1ce695f8e7935981099e57dd8156b10f7549c6a6737437ab6d5ec46569d8e37`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db2dcdb508e1abfe45c10ddac6abd068d79061ab38342bf8cf8111d749e946d3`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:174423e7c9a4fc146cc35cf17852cd9b53014c1174d8f3b74bb1ab306cb5b51b`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:9e3cbff4957db1a3766834279aa01ea59206920dfe7ba78c7fae909c2c61fb6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.5 MB (56541495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:19a96e866523c2ed7eebe2901f1e95cb9ad5733bcd27e5e9b10aef62274d5a23`

```dockerfile
```

-	Layers:
	-	`sha256:1b589f44326269a187e1c863a34a44ff2b3f84078499628c22b8391d8c1bf148`  
		Last Modified: Tue, 15 Dec 2026 22:10:45 GMT  
		Size: 56.5 MB (56513943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:66deae7ff860329d0707defd164607c147cbac1935881f5a4d0bff81037dd703`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 27.6 KB (27552 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:latest`

```console
$ docker pull odoo@sha256:8109e617439aa929910f10eca84a6e79de20c08f731989bee5f9820b76bb03d1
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
$ docker pull odoo@sha256:fd43aa3a612ad0a467de85d03b0f775f9a337ec9164a2e41f3bfe01cbd90cf42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **835.7 MB (835694134 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2294927befb535b965af94b7cb2aa0a7e1182f58a6e3debc81d542b44cff1aa7`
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
# Tue, 15 Dec 2026 21:57:58 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 21:57:58 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 21:57:58 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 21:57:58 GMT
ARG TARGETARCH=ppc64le
# Tue, 15 Dec 2026 21:57:58 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 21:58:10 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
ENV ODOO_VERSION=20.0
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Tue, 15 Dec 2026 22:05:19 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 22:05:21 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 22:05:21 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 22:05:22 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 22:05:22 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 22:05:22 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
USER odoo
# Tue, 15 Dec 2026 22:05:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 22:05:22 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18d664ed0f3bb6061341ae344a558acca16200dc6a4e78726f46d91848dfa014`  
		Last Modified: Tue, 15 Dec 2026 22:10:26 GMT  
		Size: 253.5 MB (253537709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c60badf98ea7c2a3bbf1e4c9220bd1a6b92ea2fce217f7f8082db5fe2a4238d4`  
		Last Modified: Tue, 15 Dec 2026 22:10:14 GMT  
		Size: 14.8 MB (14765328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:189f40794e6a807c84576175bbcc9200bf3e87a0ba7ca07997e9766fbf83d89a`  
		Last Modified: Tue, 15 Dec 2026 22:10:13 GMT  
		Size: 884.4 KB (884401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9653d0cc1fed670a04b7e2d202d1a06815b0543d93e81a3e0664f1d0bc30d251`  
		Last Modified: Tue, 15 Dec 2026 22:10:54 GMT  
		Size: 532.1 MB (532094139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d2c3ae2a0c89c3f71538dd6797b929970e8587a43ba14ac6fd081e41eb0fb68`  
		Last Modified: Tue, 15 Dec 2026 22:10:15 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1ce695f8e7935981099e57dd8156b10f7549c6a6737437ab6d5ec46569d8e37`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db2dcdb508e1abfe45c10ddac6abd068d79061ab38342bf8cf8111d749e946d3`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:174423e7c9a4fc146cc35cf17852cd9b53014c1174d8f3b74bb1ab306cb5b51b`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:9e3cbff4957db1a3766834279aa01ea59206920dfe7ba78c7fae909c2c61fb6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.5 MB (56541495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:19a96e866523c2ed7eebe2901f1e95cb9ad5733bcd27e5e9b10aef62274d5a23`

```dockerfile
```

-	Layers:
	-	`sha256:1b589f44326269a187e1c863a34a44ff2b3f84078499628c22b8391d8c1bf148`  
		Last Modified: Tue, 15 Dec 2026 22:10:45 GMT  
		Size: 56.5 MB (56513943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:66deae7ff860329d0707defd164607c147cbac1935881f5a4d0bff81037dd703`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 27.6 KB (27552 bytes)  
		MIME: application/vnd.in-toto+json
