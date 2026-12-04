<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `odoo`

-	[`odoo:18`](#odoo18)
-	[`odoo:18.0`](#odoo180)
-	[`odoo:18.0-20261203`](#odoo180-20261203)
-	[`odoo:19`](#odoo19)
-	[`odoo:19.0`](#odoo190)
-	[`odoo:19.0-20261203`](#odoo190-20261203)
-	[`odoo:20`](#odoo20)
-	[`odoo:20.0`](#odoo200)
-	[`odoo:20.0-20261203`](#odoo200-20261203)
-	[`odoo:latest`](#odoolatest)

## `odoo:18`

```console
$ docker pull odoo@sha256:580af0e1c1d7bd791bb085400faaf1d56be091ea91a8d0706fb73b5fa876c174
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
$ docker pull odoo@sha256:ab082daeabbe9f26b33265749fa131cfc1e01c10442337099134af1f119f2e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **678.9 MB (678877483 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f51f84b0419f4aba47f9d72cfa0acd8d8366924a7f5cb0e7ced87f5ae718291`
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
# Thu, 03 Dec 2026 23:48:34 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:48:34 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:48:34 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:48:34 GMT
ARG TARGETARCH=amd64
# Thu, 03 Dec 2026 23:48:34 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:48:39 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:41 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:41 GMT
ENV ODOO_VERSION=18.0
# Thu, 03 Dec 2026 23:49:41 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:49:41 GMT
ARG ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
# Thu, 03 Dec 2026 23:50:33 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:33 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:33 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:34 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:34 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:34 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:34 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:34 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:34 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:34 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:34 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b081455f7e31462ce73cf79b7345c367b06e30e7cd72bb6840a5b7af7af7a96`  
		Last Modified: Thu, 03 Dec 2026 23:52:09 GMT  
		Size: 241.1 MB (241136299 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c039bbeec0f3e946e0a9bec57d50b4f8ee0be1f1390e586a716219c17991d72`  
		Last Modified: Thu, 03 Dec 2026 23:51:58 GMT  
		Size: 14.2 MB (14228500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55d7b80c0b270c84489339de9adfb3f066b41ed1abcbc58d591c6922b005ffac`  
		Last Modified: Thu, 03 Dec 2026 23:51:57 GMT  
		Size: 882.1 KB (882074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05b8613cd6594316576b073347db2988582ac2413b360a297218553fa2c58acf`  
		Last Modified: Thu, 03 Dec 2026 23:52:15 GMT  
		Size: 392.8 MB (392833987 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cae32721cb1b0b91eae9ccbd7800bb6cbffea3e9180b57983d4bf30f2f5b147`  
		Last Modified: Thu, 03 Dec 2026 23:51:59 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb9fd1c90264c3b18a65b65ff03a0ce4144deba3ef0c0f8a46633f9079dbf9bf`  
		Last Modified: Thu, 03 Dec 2026 23:52:00 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b5b0842964504217e253e92ec98c50fc683162463f1f90de24815fda3f1eeb6`  
		Last Modified: Thu, 03 Dec 2026 23:52:00 GMT  
		Size: 600.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dfdb5406ec14b99b1d6e98017aebe3fb42f02c1dc48bd1a446abef8fef13c8f`  
		Last Modified: Thu, 03 Dec 2026 23:52:01 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:b7184817451df05f7f1284585945cfe65870b0b7ab7774cbe190819316efec4d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44086065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbf08360aace29912131c85336dd4069d62ff737da0448164fe2da6407cfde42`

```dockerfile
```

-	Layers:
	-	`sha256:a0a7d0250d274084ba2850987f8a82eea9d9c36cfdf1bf8c8ba5fc3986abc685`  
		Last Modified: Thu, 03 Dec 2026 23:52:01 GMT  
		Size: 44.1 MB (44058868 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:40c738339f214567e18b0b5fb2b95240bbd5354d80d8f8fc66ab782dc84a78f4`  
		Last Modified: Thu, 03 Dec 2026 23:51:57 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:2ac4a48cfb79e4f0435f18ac00a2c0d3a7a970423caab1a7d3fd39898779ba01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **675.2 MB (675224324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77074fc79732b2da89df0737032567e3a25e558cb838242941a172e0f57199e0`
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
# Thu, 03 Dec 2026 23:48:42 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:48:42 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:48:42 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:48:42 GMT
ARG TARGETARCH=arm64
# Thu, 03 Dec 2026 23:48:42 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:48:48 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:43 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:43 GMT
ENV ODOO_VERSION=18.0
# Thu, 03 Dec 2026 23:49:43 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:49:43 GMT
ARG ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
# Thu, 03 Dec 2026 23:50:46 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:46 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:46 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:46 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:46 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9bc19cc96404054a04ba1b19a2b714cb01b3059c71d9910099a1033beadaa1f`  
		Last Modified: Thu, 03 Dec 2026 23:52:25 GMT  
		Size: 238.5 MB (238474459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:447607983db801c3c4641dfcac56ffff6ef0a299fc5c16f9cd817e90285cd5c6`  
		Last Modified: Thu, 03 Dec 2026 23:52:18 GMT  
		Size: 14.2 MB (14206439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e26156c6785317c65cacf50abccbba29ae0d65e94b0728e2b2869e95df11d297`  
		Last Modified: Thu, 03 Dec 2026 23:52:17 GMT  
		Size: 882.2 KB (882172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dd9a7d737dbeeb21587335b9d5b82b287befa581e8f013a49a1e04fb5a8ed43`  
		Last Modified: Thu, 03 Dec 2026 23:52:27 GMT  
		Size: 392.7 MB (392694079 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733a1b53119048de5f975fe2de43a3b5bbb2ad1094466e836c0ee5d267570181`  
		Last Modified: Thu, 03 Dec 2026 23:52:18 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5111e8115fa652a55ebe506a36f9971a626be7911ffbb8e8dade3bb3ec8cb75`  
		Last Modified: Thu, 03 Dec 2026 23:52:19 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51c4bf600f1c39bd981a8f777bb924f18edd06ea0f1a7e11de2a83aff3801c59`  
		Last Modified: Thu, 03 Dec 2026 23:52:19 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42a139b9552839abdb9808ca9005f70ac596f9b9faf410a77eaeda8306c4c191`  
		Last Modified: Thu, 03 Dec 2026 23:52:20 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:656d48004d385bd8e5093dc9eb14a28bc521123db3ea7b77abb116e109d7eda5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44093489 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11e018a43062dc05b684a18b3d22cf183f27724342d3307f79e93c83371a5bb1`

```dockerfile
```

-	Layers:
	-	`sha256:14b1154db8e0b68630df5fc9e389befcd885cb9c4c6cec2c1f6a0c7f8baca250`  
		Last Modified: Thu, 03 Dec 2026 23:52:19 GMT  
		Size: 44.1 MB (44066140 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c6e2c00d6a23db0aa1b6c1adf4f19c44ca2e9bec40b02debf01a37860aca412`  
		Last Modified: Thu, 03 Dec 2026 23:52:17 GMT  
		Size: 27.3 KB (27349 bytes)  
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
$ docker pull odoo@sha256:580af0e1c1d7bd791bb085400faaf1d56be091ea91a8d0706fb73b5fa876c174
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
$ docker pull odoo@sha256:ab082daeabbe9f26b33265749fa131cfc1e01c10442337099134af1f119f2e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **678.9 MB (678877483 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f51f84b0419f4aba47f9d72cfa0acd8d8366924a7f5cb0e7ced87f5ae718291`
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
# Thu, 03 Dec 2026 23:48:34 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:48:34 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:48:34 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:48:34 GMT
ARG TARGETARCH=amd64
# Thu, 03 Dec 2026 23:48:34 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:48:39 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:41 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:41 GMT
ENV ODOO_VERSION=18.0
# Thu, 03 Dec 2026 23:49:41 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:49:41 GMT
ARG ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
# Thu, 03 Dec 2026 23:50:33 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:33 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:33 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:34 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:34 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:34 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:34 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:34 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:34 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:34 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:34 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b081455f7e31462ce73cf79b7345c367b06e30e7cd72bb6840a5b7af7af7a96`  
		Last Modified: Thu, 03 Dec 2026 23:52:09 GMT  
		Size: 241.1 MB (241136299 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c039bbeec0f3e946e0a9bec57d50b4f8ee0be1f1390e586a716219c17991d72`  
		Last Modified: Thu, 03 Dec 2026 23:51:58 GMT  
		Size: 14.2 MB (14228500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55d7b80c0b270c84489339de9adfb3f066b41ed1abcbc58d591c6922b005ffac`  
		Last Modified: Thu, 03 Dec 2026 23:51:57 GMT  
		Size: 882.1 KB (882074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05b8613cd6594316576b073347db2988582ac2413b360a297218553fa2c58acf`  
		Last Modified: Thu, 03 Dec 2026 23:52:15 GMT  
		Size: 392.8 MB (392833987 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cae32721cb1b0b91eae9ccbd7800bb6cbffea3e9180b57983d4bf30f2f5b147`  
		Last Modified: Thu, 03 Dec 2026 23:51:59 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb9fd1c90264c3b18a65b65ff03a0ce4144deba3ef0c0f8a46633f9079dbf9bf`  
		Last Modified: Thu, 03 Dec 2026 23:52:00 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b5b0842964504217e253e92ec98c50fc683162463f1f90de24815fda3f1eeb6`  
		Last Modified: Thu, 03 Dec 2026 23:52:00 GMT  
		Size: 600.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dfdb5406ec14b99b1d6e98017aebe3fb42f02c1dc48bd1a446abef8fef13c8f`  
		Last Modified: Thu, 03 Dec 2026 23:52:01 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:b7184817451df05f7f1284585945cfe65870b0b7ab7774cbe190819316efec4d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44086065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbf08360aace29912131c85336dd4069d62ff737da0448164fe2da6407cfde42`

```dockerfile
```

-	Layers:
	-	`sha256:a0a7d0250d274084ba2850987f8a82eea9d9c36cfdf1bf8c8ba5fc3986abc685`  
		Last Modified: Thu, 03 Dec 2026 23:52:01 GMT  
		Size: 44.1 MB (44058868 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:40c738339f214567e18b0b5fb2b95240bbd5354d80d8f8fc66ab782dc84a78f4`  
		Last Modified: Thu, 03 Dec 2026 23:51:57 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:2ac4a48cfb79e4f0435f18ac00a2c0d3a7a970423caab1a7d3fd39898779ba01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **675.2 MB (675224324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77074fc79732b2da89df0737032567e3a25e558cb838242941a172e0f57199e0`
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
# Thu, 03 Dec 2026 23:48:42 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:48:42 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:48:42 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:48:42 GMT
ARG TARGETARCH=arm64
# Thu, 03 Dec 2026 23:48:42 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:48:48 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:43 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:43 GMT
ENV ODOO_VERSION=18.0
# Thu, 03 Dec 2026 23:49:43 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:49:43 GMT
ARG ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
# Thu, 03 Dec 2026 23:50:46 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:46 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:46 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:46 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:46 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9bc19cc96404054a04ba1b19a2b714cb01b3059c71d9910099a1033beadaa1f`  
		Last Modified: Thu, 03 Dec 2026 23:52:25 GMT  
		Size: 238.5 MB (238474459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:447607983db801c3c4641dfcac56ffff6ef0a299fc5c16f9cd817e90285cd5c6`  
		Last Modified: Thu, 03 Dec 2026 23:52:18 GMT  
		Size: 14.2 MB (14206439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e26156c6785317c65cacf50abccbba29ae0d65e94b0728e2b2869e95df11d297`  
		Last Modified: Thu, 03 Dec 2026 23:52:17 GMT  
		Size: 882.2 KB (882172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dd9a7d737dbeeb21587335b9d5b82b287befa581e8f013a49a1e04fb5a8ed43`  
		Last Modified: Thu, 03 Dec 2026 23:52:27 GMT  
		Size: 392.7 MB (392694079 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733a1b53119048de5f975fe2de43a3b5bbb2ad1094466e836c0ee5d267570181`  
		Last Modified: Thu, 03 Dec 2026 23:52:18 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5111e8115fa652a55ebe506a36f9971a626be7911ffbb8e8dade3bb3ec8cb75`  
		Last Modified: Thu, 03 Dec 2026 23:52:19 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51c4bf600f1c39bd981a8f777bb924f18edd06ea0f1a7e11de2a83aff3801c59`  
		Last Modified: Thu, 03 Dec 2026 23:52:19 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42a139b9552839abdb9808ca9005f70ac596f9b9faf410a77eaeda8306c4c191`  
		Last Modified: Thu, 03 Dec 2026 23:52:20 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:656d48004d385bd8e5093dc9eb14a28bc521123db3ea7b77abb116e109d7eda5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44093489 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11e018a43062dc05b684a18b3d22cf183f27724342d3307f79e93c83371a5bb1`

```dockerfile
```

-	Layers:
	-	`sha256:14b1154db8e0b68630df5fc9e389befcd885cb9c4c6cec2c1f6a0c7f8baca250`  
		Last Modified: Thu, 03 Dec 2026 23:52:19 GMT  
		Size: 44.1 MB (44066140 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c6e2c00d6a23db0aa1b6c1adf4f19c44ca2e9bec40b02debf01a37860aca412`  
		Last Modified: Thu, 03 Dec 2026 23:52:17 GMT  
		Size: 27.3 KB (27349 bytes)  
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

## `odoo:18.0-20261203`

```console
$ docker pull odoo@sha256:580af0e1c1d7bd791bb085400faaf1d56be091ea91a8d0706fb73b5fa876c174
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:18.0-20261203` - linux; amd64

```console
$ docker pull odoo@sha256:ab082daeabbe9f26b33265749fa131cfc1e01c10442337099134af1f119f2e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **678.9 MB (678877483 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f51f84b0419f4aba47f9d72cfa0acd8d8366924a7f5cb0e7ced87f5ae718291`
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
# Thu, 03 Dec 2026 23:48:34 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:48:34 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:48:34 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:48:34 GMT
ARG TARGETARCH=amd64
# Thu, 03 Dec 2026 23:48:34 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:48:39 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:41 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:41 GMT
ENV ODOO_VERSION=18.0
# Thu, 03 Dec 2026 23:49:41 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:49:41 GMT
ARG ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
# Thu, 03 Dec 2026 23:50:33 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:33 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:33 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:34 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:34 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:34 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:34 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:34 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:34 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:34 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:34 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b081455f7e31462ce73cf79b7345c367b06e30e7cd72bb6840a5b7af7af7a96`  
		Last Modified: Thu, 03 Dec 2026 23:52:09 GMT  
		Size: 241.1 MB (241136299 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c039bbeec0f3e946e0a9bec57d50b4f8ee0be1f1390e586a716219c17991d72`  
		Last Modified: Thu, 03 Dec 2026 23:51:58 GMT  
		Size: 14.2 MB (14228500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55d7b80c0b270c84489339de9adfb3f066b41ed1abcbc58d591c6922b005ffac`  
		Last Modified: Thu, 03 Dec 2026 23:51:57 GMT  
		Size: 882.1 KB (882074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05b8613cd6594316576b073347db2988582ac2413b360a297218553fa2c58acf`  
		Last Modified: Thu, 03 Dec 2026 23:52:15 GMT  
		Size: 392.8 MB (392833987 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cae32721cb1b0b91eae9ccbd7800bb6cbffea3e9180b57983d4bf30f2f5b147`  
		Last Modified: Thu, 03 Dec 2026 23:51:59 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb9fd1c90264c3b18a65b65ff03a0ce4144deba3ef0c0f8a46633f9079dbf9bf`  
		Last Modified: Thu, 03 Dec 2026 23:52:00 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b5b0842964504217e253e92ec98c50fc683162463f1f90de24815fda3f1eeb6`  
		Last Modified: Thu, 03 Dec 2026 23:52:00 GMT  
		Size: 600.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dfdb5406ec14b99b1d6e98017aebe3fb42f02c1dc48bd1a446abef8fef13c8f`  
		Last Modified: Thu, 03 Dec 2026 23:52:01 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0-20261203` - unknown; unknown

```console
$ docker pull odoo@sha256:b7184817451df05f7f1284585945cfe65870b0b7ab7774cbe190819316efec4d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44086065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbf08360aace29912131c85336dd4069d62ff737da0448164fe2da6407cfde42`

```dockerfile
```

-	Layers:
	-	`sha256:a0a7d0250d274084ba2850987f8a82eea9d9c36cfdf1bf8c8ba5fc3986abc685`  
		Last Modified: Thu, 03 Dec 2026 23:52:01 GMT  
		Size: 44.1 MB (44058868 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:40c738339f214567e18b0b5fb2b95240bbd5354d80d8f8fc66ab782dc84a78f4`  
		Last Modified: Thu, 03 Dec 2026 23:51:57 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0-20261203` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:2ac4a48cfb79e4f0435f18ac00a2c0d3a7a970423caab1a7d3fd39898779ba01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **675.2 MB (675224324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77074fc79732b2da89df0737032567e3a25e558cb838242941a172e0f57199e0`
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
# Thu, 03 Dec 2026 23:48:42 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:48:42 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:48:42 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:48:42 GMT
ARG TARGETARCH=arm64
# Thu, 03 Dec 2026 23:48:42 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:48:48 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:43 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:43 GMT
ENV ODOO_VERSION=18.0
# Thu, 03 Dec 2026 23:49:43 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:49:43 GMT
ARG ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
# Thu, 03 Dec 2026 23:50:46 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=43bfb3cf38f28345b39f13c71757d3ddc6c71366
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:46 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:46 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:46 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:46 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:46 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9bc19cc96404054a04ba1b19a2b714cb01b3059c71d9910099a1033beadaa1f`  
		Last Modified: Thu, 03 Dec 2026 23:52:25 GMT  
		Size: 238.5 MB (238474459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:447607983db801c3c4641dfcac56ffff6ef0a299fc5c16f9cd817e90285cd5c6`  
		Last Modified: Thu, 03 Dec 2026 23:52:18 GMT  
		Size: 14.2 MB (14206439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e26156c6785317c65cacf50abccbba29ae0d65e94b0728e2b2869e95df11d297`  
		Last Modified: Thu, 03 Dec 2026 23:52:17 GMT  
		Size: 882.2 KB (882172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dd9a7d737dbeeb21587335b9d5b82b287befa581e8f013a49a1e04fb5a8ed43`  
		Last Modified: Thu, 03 Dec 2026 23:52:27 GMT  
		Size: 392.7 MB (392694079 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733a1b53119048de5f975fe2de43a3b5bbb2ad1094466e836c0ee5d267570181`  
		Last Modified: Thu, 03 Dec 2026 23:52:18 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5111e8115fa652a55ebe506a36f9971a626be7911ffbb8e8dade3bb3ec8cb75`  
		Last Modified: Thu, 03 Dec 2026 23:52:19 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51c4bf600f1c39bd981a8f777bb924f18edd06ea0f1a7e11de2a83aff3801c59`  
		Last Modified: Thu, 03 Dec 2026 23:52:19 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42a139b9552839abdb9808ca9005f70ac596f9b9faf410a77eaeda8306c4c191`  
		Last Modified: Thu, 03 Dec 2026 23:52:20 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0-20261203` - unknown; unknown

```console
$ docker pull odoo@sha256:656d48004d385bd8e5093dc9eb14a28bc521123db3ea7b77abb116e109d7eda5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44093489 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11e018a43062dc05b684a18b3d22cf183f27724342d3307f79e93c83371a5bb1`

```dockerfile
```

-	Layers:
	-	`sha256:14b1154db8e0b68630df5fc9e389befcd885cb9c4c6cec2c1f6a0c7f8baca250`  
		Last Modified: Thu, 03 Dec 2026 23:52:19 GMT  
		Size: 44.1 MB (44066140 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c6e2c00d6a23db0aa1b6c1adf4f19c44ca2e9bec40b02debf01a37860aca412`  
		Last Modified: Thu, 03 Dec 2026 23:52:17 GMT  
		Size: 27.3 KB (27349 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0-20261203` - linux; ppc64le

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

### `odoo:18.0-20261203` - unknown; unknown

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

## `odoo:19`

```console
$ docker pull odoo@sha256:bbd1adfd309c51fe0f37bb5393cd7af7daf4b0618abffefea7809659a33d73a0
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
$ docker pull odoo@sha256:d0cf9ac7f6c4fd73e73807b157a2343ef6ef0ec2bf1c60a614e455604949b136
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **704.2 MB (704224366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1fb589af0952ae7809eed51717384d6dfea2920b0cefabd8d7e4809567bb84fc`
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
# Thu, 03 Dec 2026 23:48:36 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:48:36 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:48:36 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:48:36 GMT
ARG TARGETARCH=amd64
# Thu, 03 Dec 2026 23:48:36 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:48:41 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:41 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:41 GMT
ENV ODOO_VERSION=19.0
# Thu, 03 Dec 2026 23:49:41 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:49:41 GMT
ARG ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
# Thu, 03 Dec 2026 23:50:47 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:47 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:47 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:47 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:47 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ab5f2a46a2812557ceccc7da83252fe7e53a51324e3c24e45e2062e997dd3b`  
		Last Modified: Thu, 03 Dec 2026 23:52:34 GMT  
		Size: 241.1 MB (241135768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44eb10fabc19f016d4fbe48fa1abd17bb7e24df9921532c0796976020efed8ee`  
		Last Modified: Thu, 03 Dec 2026 23:52:26 GMT  
		Size: 14.2 MB (14228437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f772fa43546280aaf774efbe314b60718d725699976914d3d110bf7a53f66d0`  
		Last Modified: Thu, 03 Dec 2026 23:52:25 GMT  
		Size: 882.0 KB (882044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ba97bc16425cb83245aa621b7e24591d308ab9bee62c0b10df6c7654d99ed15`  
		Last Modified: Thu, 03 Dec 2026 23:52:38 GMT  
		Size: 418.2 MB (418181543 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2a5dfedffe40f049ce6dc0fed5cb3309f337b25b5de2d5bdc241b143b24810a`  
		Last Modified: Thu, 03 Dec 2026 23:52:26 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11ba7d3ba905913afa3c0965e6b8d3beb9aeee69fa3a218d08129cd1adbaab40`  
		Last Modified: Thu, 03 Dec 2026 23:52:28 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17c7874ebc3bbd03d211d5c0ed1e1e309b9091bcf5820c51fa3e48d766c22cfe`  
		Last Modified: Thu, 03 Dec 2026 23:52:28 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c101dc512d8301c390a7c42638cc59a3aaf85f2655679a6b17db0bb71c82e8d1`  
		Last Modified: Thu, 03 Dec 2026 23:52:29 GMT  
		Size: 880.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:d099685964bb8cd6cddc402cab5c5cd38f98adc3ef75a85f6cee0b387a7251ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.9 MB (52852646 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fef3e0cb7de0fe36b46721dc53f143fca8826f8f45bb3826e6eea072a56e8a32`

```dockerfile
```

-	Layers:
	-	`sha256:6fb1a8ee3680a90dddd78b2526066fc99364eb769cd525cce7aeb0387d554100`  
		Last Modified: Thu, 03 Dec 2026 23:52:29 GMT  
		Size: 52.8 MB (52825449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e017164c6a3b6959447dda7ea0dde106b344781db5e22eb4be0a259a519ef3d`  
		Last Modified: Thu, 03 Dec 2026 23:52:25 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:2328887ac09b1180b812f2d2e90ba5bbb047ac869706e4bc96607889cb6cbac6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **700.6 MB (700557627 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b446a717175d7fa6ae350285225b88fadd9704e816d7da1a38d59e63af8b7938`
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
# Thu, 03 Dec 2026 23:48:39 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:48:39 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:48:39 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:48:39 GMT
ARG TARGETARCH=arm64
# Thu, 03 Dec 2026 23:48:39 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:48:45 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:39 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:39 GMT
ENV ODOO_VERSION=19.0
# Thu, 03 Dec 2026 23:49:39 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:49:39 GMT
ARG ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
# Thu, 03 Dec 2026 23:50:44 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:45 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:45 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:45 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:45 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af56a409ea0cb2ba62a2832b1d4c0b542f1411b54156f7ee5d9e818ab3f28d57`  
		Last Modified: Thu, 03 Dec 2026 23:52:45 GMT  
		Size: 238.5 MB (238474248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae090c3c858c54f2872a2593422db9270cfff4d5de6a506da9e927f03a912d7`  
		Last Modified: Thu, 03 Dec 2026 23:52:36 GMT  
		Size: 14.2 MB (14206470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1579e2b69ad08b19fa21d41701e2bbbd5fbc1edd8ea7e8f8c39a552f07f8e7c`  
		Last Modified: Thu, 03 Dec 2026 23:52:36 GMT  
		Size: 882.2 KB (882173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:746adbff2612778f475489768a4ae031c61b26428afd1f3fae042c0060754953`  
		Last Modified: Thu, 03 Dec 2026 23:52:48 GMT  
		Size: 418.0 MB (418027611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22bc47c48ccd1f580c239040fe53a62de8fe27b6e23e47e0821d41e344485bbe`  
		Last Modified: Thu, 03 Dec 2026 23:52:37 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db2886f25f6240e1aed44c0e016ba5bf789dac29e1cf0275b0b4baa671566e04`  
		Last Modified: Thu, 03 Dec 2026 23:52:38 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb6a8af7328e4e7edcdf2c48a2cf11bbfb40f25f56fa4632891bd208e61d2a44`  
		Last Modified: Thu, 03 Dec 2026 23:52:38 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f75ec525dc7264013a7e5eca764d263b338e7856f0daa6f3c99ae92f7a9e3557`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:b24eb59f211fa4d1c4b6a30b3340bb38539143a52e75cf09c428173c33d57985
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.9 MB (52860070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1dbbd82abd2d86343a4d548b7c082101e1b204c86d62594fc949ba91b53fd76`

```dockerfile
```

-	Layers:
	-	`sha256:2b56a08202fdb93695479820a01b4e24bc0a6dcb139c796936d928ff6bff1c87`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 52.8 MB (52832721 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00087bf6f4a645851ff6d4cc3e7d920e94682ab440636744cae3f12e3f34f05d`  
		Last Modified: Thu, 03 Dec 2026 23:52:36 GMT  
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
$ docker pull odoo@sha256:bbd1adfd309c51fe0f37bb5393cd7af7daf4b0618abffefea7809659a33d73a0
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
$ docker pull odoo@sha256:d0cf9ac7f6c4fd73e73807b157a2343ef6ef0ec2bf1c60a614e455604949b136
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **704.2 MB (704224366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1fb589af0952ae7809eed51717384d6dfea2920b0cefabd8d7e4809567bb84fc`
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
# Thu, 03 Dec 2026 23:48:36 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:48:36 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:48:36 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:48:36 GMT
ARG TARGETARCH=amd64
# Thu, 03 Dec 2026 23:48:36 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:48:41 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:41 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:41 GMT
ENV ODOO_VERSION=19.0
# Thu, 03 Dec 2026 23:49:41 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:49:41 GMT
ARG ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
# Thu, 03 Dec 2026 23:50:47 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:47 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:47 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:47 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:47 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ab5f2a46a2812557ceccc7da83252fe7e53a51324e3c24e45e2062e997dd3b`  
		Last Modified: Thu, 03 Dec 2026 23:52:34 GMT  
		Size: 241.1 MB (241135768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44eb10fabc19f016d4fbe48fa1abd17bb7e24df9921532c0796976020efed8ee`  
		Last Modified: Thu, 03 Dec 2026 23:52:26 GMT  
		Size: 14.2 MB (14228437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f772fa43546280aaf774efbe314b60718d725699976914d3d110bf7a53f66d0`  
		Last Modified: Thu, 03 Dec 2026 23:52:25 GMT  
		Size: 882.0 KB (882044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ba97bc16425cb83245aa621b7e24591d308ab9bee62c0b10df6c7654d99ed15`  
		Last Modified: Thu, 03 Dec 2026 23:52:38 GMT  
		Size: 418.2 MB (418181543 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2a5dfedffe40f049ce6dc0fed5cb3309f337b25b5de2d5bdc241b143b24810a`  
		Last Modified: Thu, 03 Dec 2026 23:52:26 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11ba7d3ba905913afa3c0965e6b8d3beb9aeee69fa3a218d08129cd1adbaab40`  
		Last Modified: Thu, 03 Dec 2026 23:52:28 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17c7874ebc3bbd03d211d5c0ed1e1e309b9091bcf5820c51fa3e48d766c22cfe`  
		Last Modified: Thu, 03 Dec 2026 23:52:28 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c101dc512d8301c390a7c42638cc59a3aaf85f2655679a6b17db0bb71c82e8d1`  
		Last Modified: Thu, 03 Dec 2026 23:52:29 GMT  
		Size: 880.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:d099685964bb8cd6cddc402cab5c5cd38f98adc3ef75a85f6cee0b387a7251ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.9 MB (52852646 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fef3e0cb7de0fe36b46721dc53f143fca8826f8f45bb3826e6eea072a56e8a32`

```dockerfile
```

-	Layers:
	-	`sha256:6fb1a8ee3680a90dddd78b2526066fc99364eb769cd525cce7aeb0387d554100`  
		Last Modified: Thu, 03 Dec 2026 23:52:29 GMT  
		Size: 52.8 MB (52825449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e017164c6a3b6959447dda7ea0dde106b344781db5e22eb4be0a259a519ef3d`  
		Last Modified: Thu, 03 Dec 2026 23:52:25 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:2328887ac09b1180b812f2d2e90ba5bbb047ac869706e4bc96607889cb6cbac6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **700.6 MB (700557627 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b446a717175d7fa6ae350285225b88fadd9704e816d7da1a38d59e63af8b7938`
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
# Thu, 03 Dec 2026 23:48:39 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:48:39 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:48:39 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:48:39 GMT
ARG TARGETARCH=arm64
# Thu, 03 Dec 2026 23:48:39 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:48:45 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:39 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:39 GMT
ENV ODOO_VERSION=19.0
# Thu, 03 Dec 2026 23:49:39 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:49:39 GMT
ARG ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
# Thu, 03 Dec 2026 23:50:44 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:45 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:45 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:45 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:45 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af56a409ea0cb2ba62a2832b1d4c0b542f1411b54156f7ee5d9e818ab3f28d57`  
		Last Modified: Thu, 03 Dec 2026 23:52:45 GMT  
		Size: 238.5 MB (238474248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae090c3c858c54f2872a2593422db9270cfff4d5de6a506da9e927f03a912d7`  
		Last Modified: Thu, 03 Dec 2026 23:52:36 GMT  
		Size: 14.2 MB (14206470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1579e2b69ad08b19fa21d41701e2bbbd5fbc1edd8ea7e8f8c39a552f07f8e7c`  
		Last Modified: Thu, 03 Dec 2026 23:52:36 GMT  
		Size: 882.2 KB (882173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:746adbff2612778f475489768a4ae031c61b26428afd1f3fae042c0060754953`  
		Last Modified: Thu, 03 Dec 2026 23:52:48 GMT  
		Size: 418.0 MB (418027611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22bc47c48ccd1f580c239040fe53a62de8fe27b6e23e47e0821d41e344485bbe`  
		Last Modified: Thu, 03 Dec 2026 23:52:37 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db2886f25f6240e1aed44c0e016ba5bf789dac29e1cf0275b0b4baa671566e04`  
		Last Modified: Thu, 03 Dec 2026 23:52:38 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb6a8af7328e4e7edcdf2c48a2cf11bbfb40f25f56fa4632891bd208e61d2a44`  
		Last Modified: Thu, 03 Dec 2026 23:52:38 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f75ec525dc7264013a7e5eca764d263b338e7856f0daa6f3c99ae92f7a9e3557`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:b24eb59f211fa4d1c4b6a30b3340bb38539143a52e75cf09c428173c33d57985
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.9 MB (52860070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1dbbd82abd2d86343a4d548b7c082101e1b204c86d62594fc949ba91b53fd76`

```dockerfile
```

-	Layers:
	-	`sha256:2b56a08202fdb93695479820a01b4e24bc0a6dcb139c796936d928ff6bff1c87`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 52.8 MB (52832721 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00087bf6f4a645851ff6d4cc3e7d920e94682ab440636744cae3f12e3f34f05d`  
		Last Modified: Thu, 03 Dec 2026 23:52:36 GMT  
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

## `odoo:19.0-20261203`

```console
$ docker pull odoo@sha256:bbd1adfd309c51fe0f37bb5393cd7af7daf4b0618abffefea7809659a33d73a0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:19.0-20261203` - linux; amd64

```console
$ docker pull odoo@sha256:d0cf9ac7f6c4fd73e73807b157a2343ef6ef0ec2bf1c60a614e455604949b136
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **704.2 MB (704224366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1fb589af0952ae7809eed51717384d6dfea2920b0cefabd8d7e4809567bb84fc`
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
# Thu, 03 Dec 2026 23:48:36 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:48:36 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:48:36 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:48:36 GMT
ARG TARGETARCH=amd64
# Thu, 03 Dec 2026 23:48:36 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:48:41 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:41 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:41 GMT
ENV ODOO_VERSION=19.0
# Thu, 03 Dec 2026 23:49:41 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:49:41 GMT
ARG ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
# Thu, 03 Dec 2026 23:50:47 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:47 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:47 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:47 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:47 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:47 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ab5f2a46a2812557ceccc7da83252fe7e53a51324e3c24e45e2062e997dd3b`  
		Last Modified: Thu, 03 Dec 2026 23:52:34 GMT  
		Size: 241.1 MB (241135768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44eb10fabc19f016d4fbe48fa1abd17bb7e24df9921532c0796976020efed8ee`  
		Last Modified: Thu, 03 Dec 2026 23:52:26 GMT  
		Size: 14.2 MB (14228437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f772fa43546280aaf774efbe314b60718d725699976914d3d110bf7a53f66d0`  
		Last Modified: Thu, 03 Dec 2026 23:52:25 GMT  
		Size: 882.0 KB (882044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ba97bc16425cb83245aa621b7e24591d308ab9bee62c0b10df6c7654d99ed15`  
		Last Modified: Thu, 03 Dec 2026 23:52:38 GMT  
		Size: 418.2 MB (418181543 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2a5dfedffe40f049ce6dc0fed5cb3309f337b25b5de2d5bdc241b143b24810a`  
		Last Modified: Thu, 03 Dec 2026 23:52:26 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11ba7d3ba905913afa3c0965e6b8d3beb9aeee69fa3a218d08129cd1adbaab40`  
		Last Modified: Thu, 03 Dec 2026 23:52:28 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17c7874ebc3bbd03d211d5c0ed1e1e309b9091bcf5820c51fa3e48d766c22cfe`  
		Last Modified: Thu, 03 Dec 2026 23:52:28 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c101dc512d8301c390a7c42638cc59a3aaf85f2655679a6b17db0bb71c82e8d1`  
		Last Modified: Thu, 03 Dec 2026 23:52:29 GMT  
		Size: 880.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0-20261203` - unknown; unknown

```console
$ docker pull odoo@sha256:d099685964bb8cd6cddc402cab5c5cd38f98adc3ef75a85f6cee0b387a7251ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.9 MB (52852646 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fef3e0cb7de0fe36b46721dc53f143fca8826f8f45bb3826e6eea072a56e8a32`

```dockerfile
```

-	Layers:
	-	`sha256:6fb1a8ee3680a90dddd78b2526066fc99364eb769cd525cce7aeb0387d554100`  
		Last Modified: Thu, 03 Dec 2026 23:52:29 GMT  
		Size: 52.8 MB (52825449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e017164c6a3b6959447dda7ea0dde106b344781db5e22eb4be0a259a519ef3d`  
		Last Modified: Thu, 03 Dec 2026 23:52:25 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0-20261203` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:2328887ac09b1180b812f2d2e90ba5bbb047ac869706e4bc96607889cb6cbac6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **700.6 MB (700557627 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b446a717175d7fa6ae350285225b88fadd9704e816d7da1a38d59e63af8b7938`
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
# Thu, 03 Dec 2026 23:48:39 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:48:39 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:48:39 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:48:39 GMT
ARG TARGETARCH=arm64
# Thu, 03 Dec 2026 23:48:39 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:48:45 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:39 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:49:39 GMT
ENV ODOO_VERSION=19.0
# Thu, 03 Dec 2026 23:49:39 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:49:39 GMT
ARG ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
# Thu, 03 Dec 2026 23:50:44 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=ec5e05aa01f7bec478d0657f37d76f33032e6aab
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:45 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:45 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:45 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:45 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:45 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af56a409ea0cb2ba62a2832b1d4c0b542f1411b54156f7ee5d9e818ab3f28d57`  
		Last Modified: Thu, 03 Dec 2026 23:52:45 GMT  
		Size: 238.5 MB (238474248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae090c3c858c54f2872a2593422db9270cfff4d5de6a506da9e927f03a912d7`  
		Last Modified: Thu, 03 Dec 2026 23:52:36 GMT  
		Size: 14.2 MB (14206470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1579e2b69ad08b19fa21d41701e2bbbd5fbc1edd8ea7e8f8c39a552f07f8e7c`  
		Last Modified: Thu, 03 Dec 2026 23:52:36 GMT  
		Size: 882.2 KB (882173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:746adbff2612778f475489768a4ae031c61b26428afd1f3fae042c0060754953`  
		Last Modified: Thu, 03 Dec 2026 23:52:48 GMT  
		Size: 418.0 MB (418027611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22bc47c48ccd1f580c239040fe53a62de8fe27b6e23e47e0821d41e344485bbe`  
		Last Modified: Thu, 03 Dec 2026 23:52:37 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db2886f25f6240e1aed44c0e016ba5bf789dac29e1cf0275b0b4baa671566e04`  
		Last Modified: Thu, 03 Dec 2026 23:52:38 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb6a8af7328e4e7edcdf2c48a2cf11bbfb40f25f56fa4632891bd208e61d2a44`  
		Last Modified: Thu, 03 Dec 2026 23:52:38 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f75ec525dc7264013a7e5eca764d263b338e7856f0daa6f3c99ae92f7a9e3557`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0-20261203` - unknown; unknown

```console
$ docker pull odoo@sha256:b24eb59f211fa4d1c4b6a30b3340bb38539143a52e75cf09c428173c33d57985
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.9 MB (52860070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1dbbd82abd2d86343a4d548b7c082101e1b204c86d62594fc949ba91b53fd76`

```dockerfile
```

-	Layers:
	-	`sha256:2b56a08202fdb93695479820a01b4e24bc0a6dcb139c796936d928ff6bff1c87`  
		Last Modified: Thu, 03 Dec 2026 23:52:39 GMT  
		Size: 52.8 MB (52832721 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00087bf6f4a645851ff6d4cc3e7d920e94682ab440636744cae3f12e3f34f05d`  
		Last Modified: Thu, 03 Dec 2026 23:52:36 GMT  
		Size: 27.3 KB (27349 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0-20261203` - linux; ppc64le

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

### `odoo:19.0-20261203` - unknown; unknown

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

## `odoo:20`

```console
$ docker pull odoo@sha256:d6055b1c76fab523e9e441c8ce89d8392c634a18f28f604ad4b4d89c9dcff11b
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
$ docker pull odoo@sha256:e5237d11009d07400a451d4365ace39a6a3dec78d97a4d6ba10fa94ade893548
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **813.3 MB (813298041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d452cecf059a30f7c8f129135e4a04293a516b0a46f53a4e100d7d2faeade451`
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
# Thu, 03 Dec 2026 23:45:18 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:45:18 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:45:18 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:45:18 GMT
ARG TARGETARCH=amd64
# Thu, 03 Dec 2026 23:45:18 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:45:29 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:28 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:28 GMT
ENV ODOO_VERSION=20.0
# Thu, 03 Dec 2026 23:48:28 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:48:28 GMT
ARG ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
# Thu, 03 Dec 2026 23:50:16 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:17 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:17 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:17 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:17 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8cb68bc85ddca8cc832851ea0c922bcd037eee83e1c9ab796805c4173d8aebc`  
		Last Modified: Thu, 03 Dec 2026 23:52:13 GMT  
		Size: 241.1 MB (241136186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4e2dcaade741fa72e94a20ced3589f833d4ee71684d6b56ec16bb20758d4df`  
		Last Modified: Thu, 03 Dec 2026 23:52:05 GMT  
		Size: 14.2 MB (14228486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8291ce5893feb59457ac632b969361e78f6d1d0ad1fe4ee84b3eae43e6295b64`  
		Last Modified: Thu, 03 Dec 2026 23:52:04 GMT  
		Size: 882.1 KB (882117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0f89b61ffce0bafa6ba9afd98bcf4f41e40807697eeb752f026768922d31ae7`  
		Last Modified: Thu, 03 Dec 2026 23:52:21 GMT  
		Size: 527.3 MB (527254660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93ed4a6e1f34676ef6695169abef52b09d728b1920637fe2448d7c6eff568ef6`  
		Last Modified: Thu, 03 Dec 2026 23:52:05 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27180bce8894ef745262b2adf205b7b8da672a8934a3ad29c2505daa7f0cc69c`  
		Last Modified: Thu, 03 Dec 2026 23:52:06 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba5225ebbbf09c1c33447556a9458dc67b1bed8160c94e567ce9a1db40916ffd`  
		Last Modified: Thu, 03 Dec 2026 23:52:07 GMT  
		Size: 608.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77e9f1a45e10e967ab510c8a5817f5defb0e00471ea61db6cee76553cfd6fb56`  
		Last Modified: Thu, 03 Dec 2026 23:52:08 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:81ec2b229d74e04e9a3df52117be1bc9dc7ad04ccc052e57c6cece824517ce8b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.0 MB (55969664 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e7f5ca6a314a19874b08059301eb724df7cc73f90a6558ae4d520b2ea76a68d`

```dockerfile
```

-	Layers:
	-	`sha256:d15e19e19ccaf8c88d906f6dd9c1810f51106baa419012e09d546d8d79e49ba5`  
		Last Modified: Thu, 03 Dec 2026 23:52:08 GMT  
		Size: 55.9 MB (55942173 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:055e1efcb714d633e82f8a447e22eb4fae9386366db413db001dac074ef36c9b`  
		Last Modified: Thu, 03 Dec 2026 23:52:04 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:ba760c68ba5357c5cc4130a2cc7d5b6d90cf71537d18929a09cd772d5da8fdf4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **809.6 MB (809645307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9ad6df4b8c9ff04171c091ae5853cb6939a03c2bb80ab3cc2e693dd7160d8ee`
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
# Thu, 03 Dec 2026 23:45:29 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:45:29 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:45:29 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:45:29 GMT
ARG TARGETARCH=arm64
# Thu, 03 Dec 2026 23:45:29 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:45:41 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:27 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:27 GMT
ENV ODOO_VERSION=20.0
# Thu, 03 Dec 2026 23:48:27 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:48:27 GMT
ARG ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
# Thu, 03 Dec 2026 23:50:15 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:15 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:15 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:15 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:15 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0662ec57b0496d429427cea9850cf3ee063e3795afbb376e415e6798911a81a`  
		Last Modified: Thu, 03 Dec 2026 23:52:19 GMT  
		Size: 238.5 MB (238474464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeb1b37656f44b1d13fbdf2f6827a34c1dc285724f1ba17e61d5436e51c0fc59`  
		Last Modified: Thu, 03 Dec 2026 23:52:12 GMT  
		Size: 14.2 MB (14206424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1571a92f46d4f6a704085d0350ab9e558bcecadd18958d4af4694c3f1485a939`  
		Last Modified: Thu, 03 Dec 2026 23:52:11 GMT  
		Size: 882.2 KB (882163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adfd333f6b052c99a2139fb498ecaa5625775f742a58b33e4c4e9d680012cf0e`  
		Last Modified: Thu, 03 Dec 2026 23:52:24 GMT  
		Size: 527.1 MB (527115111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9efe9a5be474207b0ec25b577fc82aa62c829bcc4f319e0a33fad409dadcf3a`  
		Last Modified: Thu, 03 Dec 2026 23:52:12 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ba75e0d8834c107c689be3fc95d2d9b435baf50a996f70175a46f8aac686280`  
		Last Modified: Thu, 03 Dec 2026 23:52:13 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a505d457683b5797569574efee646943f50832aff108e88d7c562b2367d84ff3`  
		Last Modified: Thu, 03 Dec 2026 23:52:13 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bce04b34c85b4c3944ceab07050cd37840f30303f57b24493100fc02b4f53dc`  
		Last Modified: Thu, 03 Dec 2026 23:52:15 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:e91aa0e2f624dcfb434fbfa1d1140e7299b15080223a75ab20eaff288279261f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.0 MB (55977112 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:229b31403a7fa34266e89d8d864e0e1c25085284674bc9d919e0199447c809d0`

```dockerfile
```

-	Layers:
	-	`sha256:26f492f3053f0fd4c8761e563fcb8ad25d66d7f1cf8a6cf09afe480350074200`  
		Last Modified: Thu, 03 Dec 2026 23:52:14 GMT  
		Size: 55.9 MB (55949457 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cfd723d7689ce03d88f600e90802ca0381df1cca5bc6f55890ff1aabedcf069`  
		Last Modified: Thu, 03 Dec 2026 23:52:11 GMT  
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
$ docker pull odoo@sha256:d6055b1c76fab523e9e441c8ce89d8392c634a18f28f604ad4b4d89c9dcff11b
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
$ docker pull odoo@sha256:e5237d11009d07400a451d4365ace39a6a3dec78d97a4d6ba10fa94ade893548
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **813.3 MB (813298041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d452cecf059a30f7c8f129135e4a04293a516b0a46f53a4e100d7d2faeade451`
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
# Thu, 03 Dec 2026 23:45:18 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:45:18 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:45:18 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:45:18 GMT
ARG TARGETARCH=amd64
# Thu, 03 Dec 2026 23:45:18 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:45:29 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:28 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:28 GMT
ENV ODOO_VERSION=20.0
# Thu, 03 Dec 2026 23:48:28 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:48:28 GMT
ARG ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
# Thu, 03 Dec 2026 23:50:16 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:17 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:17 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:17 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:17 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8cb68bc85ddca8cc832851ea0c922bcd037eee83e1c9ab796805c4173d8aebc`  
		Last Modified: Thu, 03 Dec 2026 23:52:13 GMT  
		Size: 241.1 MB (241136186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4e2dcaade741fa72e94a20ced3589f833d4ee71684d6b56ec16bb20758d4df`  
		Last Modified: Thu, 03 Dec 2026 23:52:05 GMT  
		Size: 14.2 MB (14228486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8291ce5893feb59457ac632b969361e78f6d1d0ad1fe4ee84b3eae43e6295b64`  
		Last Modified: Thu, 03 Dec 2026 23:52:04 GMT  
		Size: 882.1 KB (882117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0f89b61ffce0bafa6ba9afd98bcf4f41e40807697eeb752f026768922d31ae7`  
		Last Modified: Thu, 03 Dec 2026 23:52:21 GMT  
		Size: 527.3 MB (527254660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93ed4a6e1f34676ef6695169abef52b09d728b1920637fe2448d7c6eff568ef6`  
		Last Modified: Thu, 03 Dec 2026 23:52:05 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27180bce8894ef745262b2adf205b7b8da672a8934a3ad29c2505daa7f0cc69c`  
		Last Modified: Thu, 03 Dec 2026 23:52:06 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba5225ebbbf09c1c33447556a9458dc67b1bed8160c94e567ce9a1db40916ffd`  
		Last Modified: Thu, 03 Dec 2026 23:52:07 GMT  
		Size: 608.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77e9f1a45e10e967ab510c8a5817f5defb0e00471ea61db6cee76553cfd6fb56`  
		Last Modified: Thu, 03 Dec 2026 23:52:08 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:81ec2b229d74e04e9a3df52117be1bc9dc7ad04ccc052e57c6cece824517ce8b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.0 MB (55969664 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e7f5ca6a314a19874b08059301eb724df7cc73f90a6558ae4d520b2ea76a68d`

```dockerfile
```

-	Layers:
	-	`sha256:d15e19e19ccaf8c88d906f6dd9c1810f51106baa419012e09d546d8d79e49ba5`  
		Last Modified: Thu, 03 Dec 2026 23:52:08 GMT  
		Size: 55.9 MB (55942173 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:055e1efcb714d633e82f8a447e22eb4fae9386366db413db001dac074ef36c9b`  
		Last Modified: Thu, 03 Dec 2026 23:52:04 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:ba760c68ba5357c5cc4130a2cc7d5b6d90cf71537d18929a09cd772d5da8fdf4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **809.6 MB (809645307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9ad6df4b8c9ff04171c091ae5853cb6939a03c2bb80ab3cc2e693dd7160d8ee`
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
# Thu, 03 Dec 2026 23:45:29 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:45:29 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:45:29 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:45:29 GMT
ARG TARGETARCH=arm64
# Thu, 03 Dec 2026 23:45:29 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:45:41 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:27 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:27 GMT
ENV ODOO_VERSION=20.0
# Thu, 03 Dec 2026 23:48:27 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:48:27 GMT
ARG ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
# Thu, 03 Dec 2026 23:50:15 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:15 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:15 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:15 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:15 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0662ec57b0496d429427cea9850cf3ee063e3795afbb376e415e6798911a81a`  
		Last Modified: Thu, 03 Dec 2026 23:52:19 GMT  
		Size: 238.5 MB (238474464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeb1b37656f44b1d13fbdf2f6827a34c1dc285724f1ba17e61d5436e51c0fc59`  
		Last Modified: Thu, 03 Dec 2026 23:52:12 GMT  
		Size: 14.2 MB (14206424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1571a92f46d4f6a704085d0350ab9e558bcecadd18958d4af4694c3f1485a939`  
		Last Modified: Thu, 03 Dec 2026 23:52:11 GMT  
		Size: 882.2 KB (882163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adfd333f6b052c99a2139fb498ecaa5625775f742a58b33e4c4e9d680012cf0e`  
		Last Modified: Thu, 03 Dec 2026 23:52:24 GMT  
		Size: 527.1 MB (527115111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9efe9a5be474207b0ec25b577fc82aa62c829bcc4f319e0a33fad409dadcf3a`  
		Last Modified: Thu, 03 Dec 2026 23:52:12 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ba75e0d8834c107c689be3fc95d2d9b435baf50a996f70175a46f8aac686280`  
		Last Modified: Thu, 03 Dec 2026 23:52:13 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a505d457683b5797569574efee646943f50832aff108e88d7c562b2367d84ff3`  
		Last Modified: Thu, 03 Dec 2026 23:52:13 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bce04b34c85b4c3944ceab07050cd37840f30303f57b24493100fc02b4f53dc`  
		Last Modified: Thu, 03 Dec 2026 23:52:15 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:e91aa0e2f624dcfb434fbfa1d1140e7299b15080223a75ab20eaff288279261f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.0 MB (55977112 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:229b31403a7fa34266e89d8d864e0e1c25085284674bc9d919e0199447c809d0`

```dockerfile
```

-	Layers:
	-	`sha256:26f492f3053f0fd4c8761e563fcb8ad25d66d7f1cf8a6cf09afe480350074200`  
		Last Modified: Thu, 03 Dec 2026 23:52:14 GMT  
		Size: 55.9 MB (55949457 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cfd723d7689ce03d88f600e90802ca0381df1cca5bc6f55890ff1aabedcf069`  
		Last Modified: Thu, 03 Dec 2026 23:52:11 GMT  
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

## `odoo:20.0-20261203`

```console
$ docker pull odoo@sha256:d6055b1c76fab523e9e441c8ce89d8392c634a18f28f604ad4b4d89c9dcff11b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:20.0-20261203` - linux; amd64

```console
$ docker pull odoo@sha256:e5237d11009d07400a451d4365ace39a6a3dec78d97a4d6ba10fa94ade893548
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **813.3 MB (813298041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d452cecf059a30f7c8f129135e4a04293a516b0a46f53a4e100d7d2faeade451`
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
# Thu, 03 Dec 2026 23:45:18 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:45:18 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:45:18 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:45:18 GMT
ARG TARGETARCH=amd64
# Thu, 03 Dec 2026 23:45:18 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:45:29 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:28 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:28 GMT
ENV ODOO_VERSION=20.0
# Thu, 03 Dec 2026 23:48:28 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:48:28 GMT
ARG ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
# Thu, 03 Dec 2026 23:50:16 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:17 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:17 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:17 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:17 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8cb68bc85ddca8cc832851ea0c922bcd037eee83e1c9ab796805c4173d8aebc`  
		Last Modified: Thu, 03 Dec 2026 23:52:13 GMT  
		Size: 241.1 MB (241136186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4e2dcaade741fa72e94a20ced3589f833d4ee71684d6b56ec16bb20758d4df`  
		Last Modified: Thu, 03 Dec 2026 23:52:05 GMT  
		Size: 14.2 MB (14228486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8291ce5893feb59457ac632b969361e78f6d1d0ad1fe4ee84b3eae43e6295b64`  
		Last Modified: Thu, 03 Dec 2026 23:52:04 GMT  
		Size: 882.1 KB (882117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0f89b61ffce0bafa6ba9afd98bcf4f41e40807697eeb752f026768922d31ae7`  
		Last Modified: Thu, 03 Dec 2026 23:52:21 GMT  
		Size: 527.3 MB (527254660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93ed4a6e1f34676ef6695169abef52b09d728b1920637fe2448d7c6eff568ef6`  
		Last Modified: Thu, 03 Dec 2026 23:52:05 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27180bce8894ef745262b2adf205b7b8da672a8934a3ad29c2505daa7f0cc69c`  
		Last Modified: Thu, 03 Dec 2026 23:52:06 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba5225ebbbf09c1c33447556a9458dc67b1bed8160c94e567ce9a1db40916ffd`  
		Last Modified: Thu, 03 Dec 2026 23:52:07 GMT  
		Size: 608.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77e9f1a45e10e967ab510c8a5817f5defb0e00471ea61db6cee76553cfd6fb56`  
		Last Modified: Thu, 03 Dec 2026 23:52:08 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0-20261203` - unknown; unknown

```console
$ docker pull odoo@sha256:81ec2b229d74e04e9a3df52117be1bc9dc7ad04ccc052e57c6cece824517ce8b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.0 MB (55969664 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e7f5ca6a314a19874b08059301eb724df7cc73f90a6558ae4d520b2ea76a68d`

```dockerfile
```

-	Layers:
	-	`sha256:d15e19e19ccaf8c88d906f6dd9c1810f51106baa419012e09d546d8d79e49ba5`  
		Last Modified: Thu, 03 Dec 2026 23:52:08 GMT  
		Size: 55.9 MB (55942173 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:055e1efcb714d633e82f8a447e22eb4fae9386366db413db001dac074ef36c9b`  
		Last Modified: Thu, 03 Dec 2026 23:52:04 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0-20261203` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:ba760c68ba5357c5cc4130a2cc7d5b6d90cf71537d18929a09cd772d5da8fdf4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **809.6 MB (809645307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9ad6df4b8c9ff04171c091ae5853cb6939a03c2bb80ab3cc2e693dd7160d8ee`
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
# Thu, 03 Dec 2026 23:45:29 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:45:29 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:45:29 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:45:29 GMT
ARG TARGETARCH=arm64
# Thu, 03 Dec 2026 23:45:29 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:45:41 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:27 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:27 GMT
ENV ODOO_VERSION=20.0
# Thu, 03 Dec 2026 23:48:27 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:48:27 GMT
ARG ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
# Thu, 03 Dec 2026 23:50:15 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:15 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:15 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:15 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:15 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0662ec57b0496d429427cea9850cf3ee063e3795afbb376e415e6798911a81a`  
		Last Modified: Thu, 03 Dec 2026 23:52:19 GMT  
		Size: 238.5 MB (238474464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeb1b37656f44b1d13fbdf2f6827a34c1dc285724f1ba17e61d5436e51c0fc59`  
		Last Modified: Thu, 03 Dec 2026 23:52:12 GMT  
		Size: 14.2 MB (14206424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1571a92f46d4f6a704085d0350ab9e558bcecadd18958d4af4694c3f1485a939`  
		Last Modified: Thu, 03 Dec 2026 23:52:11 GMT  
		Size: 882.2 KB (882163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adfd333f6b052c99a2139fb498ecaa5625775f742a58b33e4c4e9d680012cf0e`  
		Last Modified: Thu, 03 Dec 2026 23:52:24 GMT  
		Size: 527.1 MB (527115111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9efe9a5be474207b0ec25b577fc82aa62c829bcc4f319e0a33fad409dadcf3a`  
		Last Modified: Thu, 03 Dec 2026 23:52:12 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ba75e0d8834c107c689be3fc95d2d9b435baf50a996f70175a46f8aac686280`  
		Last Modified: Thu, 03 Dec 2026 23:52:13 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a505d457683b5797569574efee646943f50832aff108e88d7c562b2367d84ff3`  
		Last Modified: Thu, 03 Dec 2026 23:52:13 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bce04b34c85b4c3944ceab07050cd37840f30303f57b24493100fc02b4f53dc`  
		Last Modified: Thu, 03 Dec 2026 23:52:15 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0-20261203` - unknown; unknown

```console
$ docker pull odoo@sha256:e91aa0e2f624dcfb434fbfa1d1140e7299b15080223a75ab20eaff288279261f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.0 MB (55977112 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:229b31403a7fa34266e89d8d864e0e1c25085284674bc9d919e0199447c809d0`

```dockerfile
```

-	Layers:
	-	`sha256:26f492f3053f0fd4c8761e563fcb8ad25d66d7f1cf8a6cf09afe480350074200`  
		Last Modified: Thu, 03 Dec 2026 23:52:14 GMT  
		Size: 55.9 MB (55949457 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cfd723d7689ce03d88f600e90802ca0381df1cca5bc6f55890ff1aabedcf069`  
		Last Modified: Thu, 03 Dec 2026 23:52:11 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0-20261203` - linux; ppc64le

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

### `odoo:20.0-20261203` - unknown; unknown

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

## `odoo:latest`

```console
$ docker pull odoo@sha256:d6055b1c76fab523e9e441c8ce89d8392c634a18f28f604ad4b4d89c9dcff11b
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
$ docker pull odoo@sha256:e5237d11009d07400a451d4365ace39a6a3dec78d97a4d6ba10fa94ade893548
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **813.3 MB (813298041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d452cecf059a30f7c8f129135e4a04293a516b0a46f53a4e100d7d2faeade451`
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
# Thu, 03 Dec 2026 23:45:18 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:45:18 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:45:18 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:45:18 GMT
ARG TARGETARCH=amd64
# Thu, 03 Dec 2026 23:45:18 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:45:29 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:28 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:28 GMT
ENV ODOO_VERSION=20.0
# Thu, 03 Dec 2026 23:48:28 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:48:28 GMT
ARG ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
# Thu, 03 Dec 2026 23:50:16 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:17 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:17 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:17 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:17 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:17 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8cb68bc85ddca8cc832851ea0c922bcd037eee83e1c9ab796805c4173d8aebc`  
		Last Modified: Thu, 03 Dec 2026 23:52:13 GMT  
		Size: 241.1 MB (241136186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4e2dcaade741fa72e94a20ced3589f833d4ee71684d6b56ec16bb20758d4df`  
		Last Modified: Thu, 03 Dec 2026 23:52:05 GMT  
		Size: 14.2 MB (14228486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8291ce5893feb59457ac632b969361e78f6d1d0ad1fe4ee84b3eae43e6295b64`  
		Last Modified: Thu, 03 Dec 2026 23:52:04 GMT  
		Size: 882.1 KB (882117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0f89b61ffce0bafa6ba9afd98bcf4f41e40807697eeb752f026768922d31ae7`  
		Last Modified: Thu, 03 Dec 2026 23:52:21 GMT  
		Size: 527.3 MB (527254660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93ed4a6e1f34676ef6695169abef52b09d728b1920637fe2448d7c6eff568ef6`  
		Last Modified: Thu, 03 Dec 2026 23:52:05 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27180bce8894ef745262b2adf205b7b8da672a8934a3ad29c2505daa7f0cc69c`  
		Last Modified: Thu, 03 Dec 2026 23:52:06 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba5225ebbbf09c1c33447556a9458dc67b1bed8160c94e567ce9a1db40916ffd`  
		Last Modified: Thu, 03 Dec 2026 23:52:07 GMT  
		Size: 608.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77e9f1a45e10e967ab510c8a5817f5defb0e00471ea61db6cee76553cfd6fb56`  
		Last Modified: Thu, 03 Dec 2026 23:52:08 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:81ec2b229d74e04e9a3df52117be1bc9dc7ad04ccc052e57c6cece824517ce8b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.0 MB (55969664 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e7f5ca6a314a19874b08059301eb724df7cc73f90a6558ae4d520b2ea76a68d`

```dockerfile
```

-	Layers:
	-	`sha256:d15e19e19ccaf8c88d906f6dd9c1810f51106baa419012e09d546d8d79e49ba5`  
		Last Modified: Thu, 03 Dec 2026 23:52:08 GMT  
		Size: 55.9 MB (55942173 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:055e1efcb714d633e82f8a447e22eb4fae9386366db413db001dac074ef36c9b`  
		Last Modified: Thu, 03 Dec 2026 23:52:04 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:latest` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:ba760c68ba5357c5cc4130a2cc7d5b6d90cf71537d18929a09cd772d5da8fdf4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **809.6 MB (809645307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9ad6df4b8c9ff04171c091ae5853cb6939a03c2bb80ab3cc2e693dd7160d8ee`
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
# Thu, 03 Dec 2026 23:45:29 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Thu, 03 Dec 2026 23:45:29 GMT
SHELL [/bin/bash -xo pipefail -c]
# Thu, 03 Dec 2026 23:45:29 GMT
ENV LANG=en_US.UTF-8
# Thu, 03 Dec 2026 23:45:29 GMT
ARG TARGETARCH=arm64
# Thu, 03 Dec 2026 23:45:29 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Thu, 03 Dec 2026 23:45:41 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:27 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 23:48:27 GMT
ENV ODOO_VERSION=20.0
# Thu, 03 Dec 2026 23:48:27 GMT
ARG ODOO_RELEASE=20261203
# Thu, 03 Dec 2026 23:48:27 GMT
ARG ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
# Thu, 03 Dec 2026 23:50:15 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
COPY ./entrypoint.sh / # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261203 ODOO_SHA=f608f83dc599736e28b823c1336a6ea532384106
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Thu, 03 Dec 2026 23:50:15 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Thu, 03 Dec 2026 23:50:15 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Thu, 03 Dec 2026 23:50:15 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Thu, 03 Dec 2026 23:50:15 GMT
USER odoo
# Thu, 03 Dec 2026 23:50:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 03 Dec 2026 23:50:15 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0662ec57b0496d429427cea9850cf3ee063e3795afbb376e415e6798911a81a`  
		Last Modified: Thu, 03 Dec 2026 23:52:19 GMT  
		Size: 238.5 MB (238474464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeb1b37656f44b1d13fbdf2f6827a34c1dc285724f1ba17e61d5436e51c0fc59`  
		Last Modified: Thu, 03 Dec 2026 23:52:12 GMT  
		Size: 14.2 MB (14206424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1571a92f46d4f6a704085d0350ab9e558bcecadd18958d4af4694c3f1485a939`  
		Last Modified: Thu, 03 Dec 2026 23:52:11 GMT  
		Size: 882.2 KB (882163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adfd333f6b052c99a2139fb498ecaa5625775f742a58b33e4c4e9d680012cf0e`  
		Last Modified: Thu, 03 Dec 2026 23:52:24 GMT  
		Size: 527.1 MB (527115111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9efe9a5be474207b0ec25b577fc82aa62c829bcc4f319e0a33fad409dadcf3a`  
		Last Modified: Thu, 03 Dec 2026 23:52:12 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ba75e0d8834c107c689be3fc95d2d9b435baf50a996f70175a46f8aac686280`  
		Last Modified: Thu, 03 Dec 2026 23:52:13 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a505d457683b5797569574efee646943f50832aff108e88d7c562b2367d84ff3`  
		Last Modified: Thu, 03 Dec 2026 23:52:13 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bce04b34c85b4c3944ceab07050cd37840f30303f57b24493100fc02b4f53dc`  
		Last Modified: Thu, 03 Dec 2026 23:52:15 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:e91aa0e2f624dcfb434fbfa1d1140e7299b15080223a75ab20eaff288279261f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.0 MB (55977112 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:229b31403a7fa34266e89d8d864e0e1c25085284674bc9d919e0199447c809d0`

```dockerfile
```

-	Layers:
	-	`sha256:26f492f3053f0fd4c8761e563fcb8ad25d66d7f1cf8a6cf09afe480350074200`  
		Last Modified: Thu, 03 Dec 2026 23:52:14 GMT  
		Size: 55.9 MB (55949457 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cfd723d7689ce03d88f600e90802ca0381df1cca5bc6f55890ff1aabedcf069`  
		Last Modified: Thu, 03 Dec 2026 23:52:11 GMT  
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
