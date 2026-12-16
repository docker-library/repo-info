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
$ docker pull odoo@sha256:023c454f2b31d7158be14895aabb9143a1699df35216c2f126cbf921741303fe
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
$ docker pull odoo@sha256:352d71086028309b16f44895c8cdde009ce0879368772cd1318865b3de65e154
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **676.6 MB (676608921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0fe45fa683ff1e5a03c9356fec0cb8756dd10463437c4f9d0dc967276900417`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:52 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:47:52 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:47:52 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:47:52 GMT
ARG TARGETARCH=amd64
# Wed, 16 Dec 2026 02:47:52 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:47:57 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:54 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:54 GMT
ENV ODOO_VERSION=18.0
# Wed, 16 Dec 2026 02:50:54 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:50:54 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Wed, 16 Dec 2026 02:52:10 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:52:10 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:52:10 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:52:10 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
USER odoo
# Wed, 16 Dec 2026 02:52:10 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:52:10 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49d4f9527371da5e551e3b6395de8e8d17d2cc79f2ac56a9265becb49db4f2fa`  
		Last Modified: Wed, 16 Dec 2026 02:53:36 GMT  
		Size: 238.7 MB (238736305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b56efec22fcb1d09af396ca6f2f6aac4521e781bd95b20c8e12be8e5d2e5a1b`  
		Last Modified: Wed, 16 Dec 2026 02:53:26 GMT  
		Size: 14.2 MB (14228475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5325d68e10de20db5fd575cd2cca2b1309dd7ec6ddb83d8f43c62ac9154e1583`  
		Last Modified: Wed, 16 Dec 2026 02:53:25 GMT  
		Size: 883.0 KB (882995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95e667529ce4a256176b7f6dee0563ee34dcde13c07fe88c50fd975b6dc26259`  
		Last Modified: Wed, 16 Dec 2026 02:53:40 GMT  
		Size: 393.0 MB (392962524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d61af81b2cd28e4ce90c2e2e5b8d8a5b7a6d9d96c175ca9ea624b5908556eff9`  
		Last Modified: Wed, 16 Dec 2026 02:53:26 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1b272c15b83f7efc90844ce0f2c91d2d3dff9a952f4f8118cfb84baa6a18cde`  
		Last Modified: Wed, 16 Dec 2026 02:53:27 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48c540180802bb74f709fda0ec5cd2684c73948bb618f24ae9d316a8625e1ec3`  
		Last Modified: Wed, 16 Dec 2026 02:53:28 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a2dafde4fab897b3d1ee579a7249dfc97460c070d407f1a1fff8b68d0fef14`  
		Last Modified: Wed, 16 Dec 2026 02:53:28 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:8ed50ea6aeda6aa98f4b6a07ff3092220c48ca8478ff358d85a408a0966014d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44197157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:222fd5a3f91c9594993c467ca729cfb2f24ced02fac25a37ab5ad82a9a12e36b`

```dockerfile
```

-	Layers:
	-	`sha256:cd13cfeb04402f0e28875ba0c305f794c034871106b0d071be253683edf53ba1`  
		Last Modified: Wed, 16 Dec 2026 02:53:28 GMT  
		Size: 44.2 MB (44169960 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:508b3f8ff96c7ef5079e2223e262539e960e148d55aaea735200ffa942230225`  
		Last Modified: Wed, 16 Dec 2026 02:53:25 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:7beeca07c091d9e1b32775bd520901539786e23cd7416442347d658cc12a2175
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **673.1 MB (673086560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db9267620d4713e89844e8f2a7e6da8cb753455852e60622cebeaa67adf18f06`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:49:17 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:49:17 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:49:17 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:49:17 GMT
ARG TARGETARCH=arm64
# Wed, 16 Dec 2026 02:49:17 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:49:23 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:16 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:16 GMT
ENV ODOO_VERSION=18.0
# Wed, 16 Dec 2026 02:52:16 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:52:16 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Wed, 16 Dec 2026 02:53:40 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:53:40 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:53:40 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:53:40 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
USER odoo
# Wed, 16 Dec 2026 02:53:40 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:53:40 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:044d9735dda8ddcd351af30cd7b39b5958527c8931e5ddf3e03554d2e04a3367`  
		Last Modified: Wed, 16 Dec 2026 02:55:16 GMT  
		Size: 236.2 MB (236198917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a267999c8a1e19d61cb24b66f0e04cdd99fab3a9dade8146fbdca7862c82021b`  
		Last Modified: Wed, 16 Dec 2026 02:55:04 GMT  
		Size: 14.2 MB (14206266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7375ae5432d6a30210de7838f6b14325bb2d90ccfaa0b417fb714f3801ddc3c3`  
		Last Modified: Wed, 16 Dec 2026 02:55:03 GMT  
		Size: 883.0 KB (882972 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae9f7535a99fffa031ae2178179d35b513896420ef34e4b048a36ed38875ebe`  
		Last Modified: Wed, 16 Dec 2026 02:55:19 GMT  
		Size: 392.8 MB (392827895 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a020fb9cd471b180e36db0e0479becbf518bdf687fd33da8acb55388ab96fbb`  
		Last Modified: Wed, 16 Dec 2026 02:55:04 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6706ce18d32d8631930a08d9f43c0c055bcaecdbb792823f31d4413859acbe9`  
		Last Modified: Wed, 16 Dec 2026 02:55:06 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:601157bde3d17f60dcd59cdf6e5c7ddccf718b7286ecea7e5e402562fd18a7b3`  
		Last Modified: Wed, 16 Dec 2026 02:55:06 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09841c9837cbd24730820cc4562b21b63538d305440a58c92013b5c57ad9015f`  
		Last Modified: Wed, 16 Dec 2026 02:55:07 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:449e8f39a609cf107fba9338a920b2c000dfdee6eed2915abe27ddf26b046f5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44204581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a35eb6efb8bc502e8a2a3082d839be42d667c5d6f065787b63e9393dc63165be`

```dockerfile
```

-	Layers:
	-	`sha256:1dec6730aa2ec338722179ed235a32f690f760ea8b3f8757ba1b7fe6efa8cb53`  
		Last Modified: Wed, 16 Dec 2026 02:55:07 GMT  
		Size: 44.2 MB (44177232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:084155b2b838c1051be72f112596b1a4970c96a34d8f8ae6ac07aa18389950eb`  
		Last Modified: Wed, 16 Dec 2026 02:55:03 GMT  
		Size: 27.3 KB (27349 bytes)  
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
$ docker pull odoo@sha256:023c454f2b31d7158be14895aabb9143a1699df35216c2f126cbf921741303fe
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
$ docker pull odoo@sha256:352d71086028309b16f44895c8cdde009ce0879368772cd1318865b3de65e154
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **676.6 MB (676608921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0fe45fa683ff1e5a03c9356fec0cb8756dd10463437c4f9d0dc967276900417`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:52 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:47:52 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:47:52 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:47:52 GMT
ARG TARGETARCH=amd64
# Wed, 16 Dec 2026 02:47:52 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:47:57 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:54 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:54 GMT
ENV ODOO_VERSION=18.0
# Wed, 16 Dec 2026 02:50:54 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:50:54 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Wed, 16 Dec 2026 02:52:10 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:52:10 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:52:10 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:52:10 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
USER odoo
# Wed, 16 Dec 2026 02:52:10 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:52:10 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49d4f9527371da5e551e3b6395de8e8d17d2cc79f2ac56a9265becb49db4f2fa`  
		Last Modified: Wed, 16 Dec 2026 02:53:36 GMT  
		Size: 238.7 MB (238736305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b56efec22fcb1d09af396ca6f2f6aac4521e781bd95b20c8e12be8e5d2e5a1b`  
		Last Modified: Wed, 16 Dec 2026 02:53:26 GMT  
		Size: 14.2 MB (14228475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5325d68e10de20db5fd575cd2cca2b1309dd7ec6ddb83d8f43c62ac9154e1583`  
		Last Modified: Wed, 16 Dec 2026 02:53:25 GMT  
		Size: 883.0 KB (882995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95e667529ce4a256176b7f6dee0563ee34dcde13c07fe88c50fd975b6dc26259`  
		Last Modified: Wed, 16 Dec 2026 02:53:40 GMT  
		Size: 393.0 MB (392962524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d61af81b2cd28e4ce90c2e2e5b8d8a5b7a6d9d96c175ca9ea624b5908556eff9`  
		Last Modified: Wed, 16 Dec 2026 02:53:26 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1b272c15b83f7efc90844ce0f2c91d2d3dff9a952f4f8118cfb84baa6a18cde`  
		Last Modified: Wed, 16 Dec 2026 02:53:27 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48c540180802bb74f709fda0ec5cd2684c73948bb618f24ae9d316a8625e1ec3`  
		Last Modified: Wed, 16 Dec 2026 02:53:28 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a2dafde4fab897b3d1ee579a7249dfc97460c070d407f1a1fff8b68d0fef14`  
		Last Modified: Wed, 16 Dec 2026 02:53:28 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:8ed50ea6aeda6aa98f4b6a07ff3092220c48ca8478ff358d85a408a0966014d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44197157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:222fd5a3f91c9594993c467ca729cfb2f24ced02fac25a37ab5ad82a9a12e36b`

```dockerfile
```

-	Layers:
	-	`sha256:cd13cfeb04402f0e28875ba0c305f794c034871106b0d071be253683edf53ba1`  
		Last Modified: Wed, 16 Dec 2026 02:53:28 GMT  
		Size: 44.2 MB (44169960 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:508b3f8ff96c7ef5079e2223e262539e960e148d55aaea735200ffa942230225`  
		Last Modified: Wed, 16 Dec 2026 02:53:25 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:7beeca07c091d9e1b32775bd520901539786e23cd7416442347d658cc12a2175
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **673.1 MB (673086560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db9267620d4713e89844e8f2a7e6da8cb753455852e60622cebeaa67adf18f06`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:49:17 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:49:17 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:49:17 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:49:17 GMT
ARG TARGETARCH=arm64
# Wed, 16 Dec 2026 02:49:17 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:49:23 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:16 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:16 GMT
ENV ODOO_VERSION=18.0
# Wed, 16 Dec 2026 02:52:16 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:52:16 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Wed, 16 Dec 2026 02:53:40 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:53:40 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:53:40 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:53:40 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
USER odoo
# Wed, 16 Dec 2026 02:53:40 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:53:40 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:044d9735dda8ddcd351af30cd7b39b5958527c8931e5ddf3e03554d2e04a3367`  
		Last Modified: Wed, 16 Dec 2026 02:55:16 GMT  
		Size: 236.2 MB (236198917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a267999c8a1e19d61cb24b66f0e04cdd99fab3a9dade8146fbdca7862c82021b`  
		Last Modified: Wed, 16 Dec 2026 02:55:04 GMT  
		Size: 14.2 MB (14206266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7375ae5432d6a30210de7838f6b14325bb2d90ccfaa0b417fb714f3801ddc3c3`  
		Last Modified: Wed, 16 Dec 2026 02:55:03 GMT  
		Size: 883.0 KB (882972 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae9f7535a99fffa031ae2178179d35b513896420ef34e4b048a36ed38875ebe`  
		Last Modified: Wed, 16 Dec 2026 02:55:19 GMT  
		Size: 392.8 MB (392827895 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a020fb9cd471b180e36db0e0479becbf518bdf687fd33da8acb55388ab96fbb`  
		Last Modified: Wed, 16 Dec 2026 02:55:04 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6706ce18d32d8631930a08d9f43c0c055bcaecdbb792823f31d4413859acbe9`  
		Last Modified: Wed, 16 Dec 2026 02:55:06 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:601157bde3d17f60dcd59cdf6e5c7ddccf718b7286ecea7e5e402562fd18a7b3`  
		Last Modified: Wed, 16 Dec 2026 02:55:06 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09841c9837cbd24730820cc4562b21b63538d305440a58c92013b5c57ad9015f`  
		Last Modified: Wed, 16 Dec 2026 02:55:07 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:449e8f39a609cf107fba9338a920b2c000dfdee6eed2915abe27ddf26b046f5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44204581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a35eb6efb8bc502e8a2a3082d839be42d667c5d6f065787b63e9393dc63165be`

```dockerfile
```

-	Layers:
	-	`sha256:1dec6730aa2ec338722179ed235a32f690f760ea8b3f8757ba1b7fe6efa8cb53`  
		Last Modified: Wed, 16 Dec 2026 02:55:07 GMT  
		Size: 44.2 MB (44177232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:084155b2b838c1051be72f112596b1a4970c96a34d8f8ae6ac07aa18389950eb`  
		Last Modified: Wed, 16 Dec 2026 02:55:03 GMT  
		Size: 27.3 KB (27349 bytes)  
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
$ docker pull odoo@sha256:023c454f2b31d7158be14895aabb9143a1699df35216c2f126cbf921741303fe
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
$ docker pull odoo@sha256:352d71086028309b16f44895c8cdde009ce0879368772cd1318865b3de65e154
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **676.6 MB (676608921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0fe45fa683ff1e5a03c9356fec0cb8756dd10463437c4f9d0dc967276900417`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:52 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:47:52 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:47:52 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:47:52 GMT
ARG TARGETARCH=amd64
# Wed, 16 Dec 2026 02:47:52 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:47:57 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:54 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:54 GMT
ENV ODOO_VERSION=18.0
# Wed, 16 Dec 2026 02:50:54 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:50:54 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Wed, 16 Dec 2026 02:52:10 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:52:10 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:52:10 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:52:10 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
USER odoo
# Wed, 16 Dec 2026 02:52:10 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:52:10 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49d4f9527371da5e551e3b6395de8e8d17d2cc79f2ac56a9265becb49db4f2fa`  
		Last Modified: Wed, 16 Dec 2026 02:53:36 GMT  
		Size: 238.7 MB (238736305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b56efec22fcb1d09af396ca6f2f6aac4521e781bd95b20c8e12be8e5d2e5a1b`  
		Last Modified: Wed, 16 Dec 2026 02:53:26 GMT  
		Size: 14.2 MB (14228475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5325d68e10de20db5fd575cd2cca2b1309dd7ec6ddb83d8f43c62ac9154e1583`  
		Last Modified: Wed, 16 Dec 2026 02:53:25 GMT  
		Size: 883.0 KB (882995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95e667529ce4a256176b7f6dee0563ee34dcde13c07fe88c50fd975b6dc26259`  
		Last Modified: Wed, 16 Dec 2026 02:53:40 GMT  
		Size: 393.0 MB (392962524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d61af81b2cd28e4ce90c2e2e5b8d8a5b7a6d9d96c175ca9ea624b5908556eff9`  
		Last Modified: Wed, 16 Dec 2026 02:53:26 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1b272c15b83f7efc90844ce0f2c91d2d3dff9a952f4f8118cfb84baa6a18cde`  
		Last Modified: Wed, 16 Dec 2026 02:53:27 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48c540180802bb74f709fda0ec5cd2684c73948bb618f24ae9d316a8625e1ec3`  
		Last Modified: Wed, 16 Dec 2026 02:53:28 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a2dafde4fab897b3d1ee579a7249dfc97460c070d407f1a1fff8b68d0fef14`  
		Last Modified: Wed, 16 Dec 2026 02:53:28 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:8ed50ea6aeda6aa98f4b6a07ff3092220c48ca8478ff358d85a408a0966014d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44197157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:222fd5a3f91c9594993c467ca729cfb2f24ced02fac25a37ab5ad82a9a12e36b`

```dockerfile
```

-	Layers:
	-	`sha256:cd13cfeb04402f0e28875ba0c305f794c034871106b0d071be253683edf53ba1`  
		Last Modified: Wed, 16 Dec 2026 02:53:28 GMT  
		Size: 44.2 MB (44169960 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:508b3f8ff96c7ef5079e2223e262539e960e148d55aaea735200ffa942230225`  
		Last Modified: Wed, 16 Dec 2026 02:53:25 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0-20261215` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:7beeca07c091d9e1b32775bd520901539786e23cd7416442347d658cc12a2175
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **673.1 MB (673086560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db9267620d4713e89844e8f2a7e6da8cb753455852e60622cebeaa67adf18f06`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:49:17 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:49:17 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:49:17 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:49:17 GMT
ARG TARGETARCH=arm64
# Wed, 16 Dec 2026 02:49:17 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:49:23 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:16 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:16 GMT
ENV ODOO_VERSION=18.0
# Wed, 16 Dec 2026 02:52:16 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:52:16 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Wed, 16 Dec 2026 02:53:40 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:53:40 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:53:40 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:53:40 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:53:40 GMT
USER odoo
# Wed, 16 Dec 2026 02:53:40 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:53:40 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:044d9735dda8ddcd351af30cd7b39b5958527c8931e5ddf3e03554d2e04a3367`  
		Last Modified: Wed, 16 Dec 2026 02:55:16 GMT  
		Size: 236.2 MB (236198917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a267999c8a1e19d61cb24b66f0e04cdd99fab3a9dade8146fbdca7862c82021b`  
		Last Modified: Wed, 16 Dec 2026 02:55:04 GMT  
		Size: 14.2 MB (14206266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7375ae5432d6a30210de7838f6b14325bb2d90ccfaa0b417fb714f3801ddc3c3`  
		Last Modified: Wed, 16 Dec 2026 02:55:03 GMT  
		Size: 883.0 KB (882972 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae9f7535a99fffa031ae2178179d35b513896420ef34e4b048a36ed38875ebe`  
		Last Modified: Wed, 16 Dec 2026 02:55:19 GMT  
		Size: 392.8 MB (392827895 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a020fb9cd471b180e36db0e0479becbf518bdf687fd33da8acb55388ab96fbb`  
		Last Modified: Wed, 16 Dec 2026 02:55:04 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6706ce18d32d8631930a08d9f43c0c055bcaecdbb792823f31d4413859acbe9`  
		Last Modified: Wed, 16 Dec 2026 02:55:06 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:601157bde3d17f60dcd59cdf6e5c7ddccf718b7286ecea7e5e402562fd18a7b3`  
		Last Modified: Wed, 16 Dec 2026 02:55:06 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09841c9837cbd24730820cc4562b21b63538d305440a58c92013b5c57ad9015f`  
		Last Modified: Wed, 16 Dec 2026 02:55:07 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:449e8f39a609cf107fba9338a920b2c000dfdee6eed2915abe27ddf26b046f5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44204581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a35eb6efb8bc502e8a2a3082d839be42d667c5d6f065787b63e9393dc63165be`

```dockerfile
```

-	Layers:
	-	`sha256:1dec6730aa2ec338722179ed235a32f690f760ea8b3f8757ba1b7fe6efa8cb53`  
		Last Modified: Wed, 16 Dec 2026 02:55:07 GMT  
		Size: 44.2 MB (44177232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:084155b2b838c1051be72f112596b1a4970c96a34d8f8ae6ac07aa18389950eb`  
		Last Modified: Wed, 16 Dec 2026 02:55:03 GMT  
		Size: 27.3 KB (27349 bytes)  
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
$ docker pull odoo@sha256:cf790ba0f279cfc6bbbd2dd1400219170ca8592ddd15be1978bd9319e0e501ab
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
$ docker pull odoo@sha256:739e150d5208139b300cd43133fd7b8520a2d6a8adbe80bc56383422cbfc3f52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **703.6 MB (703611824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4158e4639bab61ba0b949318c0cdeac71cdf205487a15470496fd70ff410851f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:51 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:47:51 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:47:51 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:47:51 GMT
ARG TARGETARCH=amd64
# Wed, 16 Dec 2026 02:47:51 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:47:56 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:53 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:53 GMT
ENV ODOO_VERSION=19.0
# Wed, 16 Dec 2026 02:50:53 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:50:53 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Wed, 16 Dec 2026 02:52:17 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:52:18 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:52:18 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:52:18 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
USER odoo
# Wed, 16 Dec 2026 02:52:18 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:52:18 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58cb7f673da81bb94069cf42018ef799119adc063eafca402fb3ed0949c7f84e`  
		Last Modified: Wed, 16 Dec 2026 02:53:58 GMT  
		Size: 238.7 MB (238735821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474077cd37d7afb62b7585a5dd30051353a8b530a56c9fd5f60124d1728fd6bd`  
		Last Modified: Wed, 16 Dec 2026 02:53:50 GMT  
		Size: 14.2 MB (14228501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbfe8274f772ac9b944ea23177877cc8c645c675d324f79369f9c3ea84c77c20`  
		Last Modified: Wed, 16 Dec 2026 02:53:49 GMT  
		Size: 883.0 KB (882950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be4eefc09e68075e3198d786bb2c77c3555c0800b6060a22f07e17cd6406ec93`  
		Last Modified: Wed, 16 Dec 2026 02:54:01 GMT  
		Size: 420.0 MB (419965981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4256a0fdb653baa277a3c58ca008497687816e123f8049749cc6eadf7208bb12`  
		Last Modified: Wed, 16 Dec 2026 02:53:51 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ad82723c7a703e60a7469630d9a7331b01fc4ed7b47cf14b230fb8e79d3548f`  
		Last Modified: Wed, 16 Dec 2026 02:53:52 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39fc5a9d369df6d4741a3c48ee1596eb8e5aac17a6df2465eb0c8bbf924da2cd`  
		Last Modified: Wed, 16 Dec 2026 02:53:52 GMT  
		Size: 595.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72b98704875a4c108d0cdfba6e2d2f41cf6eb7a46db5e29b8eaddf42b6c5c75d`  
		Last Modified: Wed, 16 Dec 2026 02:53:53 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:c7720ffa9ae07e3a8deea24934badbe3ba945d1a369a93fa06d0510fc1ecea46
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.2 MB (53244980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81ba8d95dacd6d0c599fad64fe99468f8bcf4ca02990f5e5707b6eee987e30ba`

```dockerfile
```

-	Layers:
	-	`sha256:a3fd8a7e9bd8c7cc8136dd8a0b03acadbe690dee5846be230a79f4f507fa9b1c`  
		Last Modified: Wed, 16 Dec 2026 02:53:52 GMT  
		Size: 53.2 MB (53217783 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f1fda75c97e87e9e565a101602154ad3557e0bd40fb1361fa4d8aeca0ca4949`  
		Last Modified: Wed, 16 Dec 2026 02:53:49 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:d9bb2d5f36af5168599bd3b20686b31ab0cae5a43a24d2800464310749ce7f09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **700.1 MB (700096999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cdebc30ac183146be52153d152367bc4b70497e0b671b070666d9ea7182df3d8`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:49:15 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:49:15 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:49:15 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:49:15 GMT
ARG TARGETARCH=arm64
# Wed, 16 Dec 2026 02:49:15 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:49:22 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
ENV ODOO_VERSION=19.0
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Wed, 16 Dec 2026 02:53:53 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:53:53 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:53:53 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:53:53 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
USER odoo
# Wed, 16 Dec 2026 02:53:53 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:53:53 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a00d858a3f9fdd92a9bcf315a4cbc0ec3e77f9ddb33756d47ef6a3cb8e2db3e0`  
		Last Modified: Wed, 16 Dec 2026 02:55:53 GMT  
		Size: 236.2 MB (236199295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbb8a0cb70a730da764fb5d71d13a38de0c39b4ff444d7f75c067216368620e`  
		Last Modified: Wed, 16 Dec 2026 02:55:46 GMT  
		Size: 14.2 MB (14206320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a2d8dab307c6495b80fdb4955fa23b17cc3b4cfc11e6c39a04610ad61d5675a`  
		Last Modified: Wed, 16 Dec 2026 02:55:44 GMT  
		Size: 883.0 KB (882992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c2378d1f25a773936908bd1fcc733cfc41d9fa5b2e88607d520007b3b1c6dc`  
		Last Modified: Wed, 16 Dec 2026 02:55:56 GMT  
		Size: 419.8 MB (419837929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39661217e7d728c3df714faf450ecba8f203b2a34365a85a97bd012d94465b56`  
		Last Modified: Wed, 16 Dec 2026 02:55:46 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c73754d48002134ec53f82a367d39611b50e482538177b5da6e6ef1a9602e0a`  
		Last Modified: Wed, 16 Dec 2026 02:55:47 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f200c0e563f094e063b5ac606adcddab23e135652feb01bef40f2851d7a8a10`  
		Last Modified: Wed, 16 Dec 2026 02:55:47 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dcb6743aac05ba9b17286c65791bef250626086ddb9894e382baeb0986eaa82`  
		Last Modified: Wed, 16 Dec 2026 02:55:48 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:662a91c45d380810e135d8c55917dd8998c65fdb8a7f403ebe6a17284143043c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53252404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fe443f8c1a85eb727deb24bba15af0d21a09bfb492cabb5786ee44a97f2c545`

```dockerfile
```

-	Layers:
	-	`sha256:07baf34f469c5d5692811a170fffdd386dac81c89a102f50815791c3427054c9`  
		Last Modified: Wed, 16 Dec 2026 02:55:48 GMT  
		Size: 53.2 MB (53225055 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:92aa76e64840b036caedf8175e92c2ad12e17ee31248f3f672ee10381696752e`  
		Last Modified: Wed, 16 Dec 2026 02:55:44 GMT  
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
$ docker pull odoo@sha256:cf790ba0f279cfc6bbbd2dd1400219170ca8592ddd15be1978bd9319e0e501ab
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
$ docker pull odoo@sha256:739e150d5208139b300cd43133fd7b8520a2d6a8adbe80bc56383422cbfc3f52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **703.6 MB (703611824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4158e4639bab61ba0b949318c0cdeac71cdf205487a15470496fd70ff410851f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:51 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:47:51 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:47:51 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:47:51 GMT
ARG TARGETARCH=amd64
# Wed, 16 Dec 2026 02:47:51 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:47:56 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:53 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:53 GMT
ENV ODOO_VERSION=19.0
# Wed, 16 Dec 2026 02:50:53 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:50:53 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Wed, 16 Dec 2026 02:52:17 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:52:18 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:52:18 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:52:18 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
USER odoo
# Wed, 16 Dec 2026 02:52:18 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:52:18 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58cb7f673da81bb94069cf42018ef799119adc063eafca402fb3ed0949c7f84e`  
		Last Modified: Wed, 16 Dec 2026 02:53:58 GMT  
		Size: 238.7 MB (238735821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474077cd37d7afb62b7585a5dd30051353a8b530a56c9fd5f60124d1728fd6bd`  
		Last Modified: Wed, 16 Dec 2026 02:53:50 GMT  
		Size: 14.2 MB (14228501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbfe8274f772ac9b944ea23177877cc8c645c675d324f79369f9c3ea84c77c20`  
		Last Modified: Wed, 16 Dec 2026 02:53:49 GMT  
		Size: 883.0 KB (882950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be4eefc09e68075e3198d786bb2c77c3555c0800b6060a22f07e17cd6406ec93`  
		Last Modified: Wed, 16 Dec 2026 02:54:01 GMT  
		Size: 420.0 MB (419965981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4256a0fdb653baa277a3c58ca008497687816e123f8049749cc6eadf7208bb12`  
		Last Modified: Wed, 16 Dec 2026 02:53:51 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ad82723c7a703e60a7469630d9a7331b01fc4ed7b47cf14b230fb8e79d3548f`  
		Last Modified: Wed, 16 Dec 2026 02:53:52 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39fc5a9d369df6d4741a3c48ee1596eb8e5aac17a6df2465eb0c8bbf924da2cd`  
		Last Modified: Wed, 16 Dec 2026 02:53:52 GMT  
		Size: 595.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72b98704875a4c108d0cdfba6e2d2f41cf6eb7a46db5e29b8eaddf42b6c5c75d`  
		Last Modified: Wed, 16 Dec 2026 02:53:53 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:c7720ffa9ae07e3a8deea24934badbe3ba945d1a369a93fa06d0510fc1ecea46
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.2 MB (53244980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81ba8d95dacd6d0c599fad64fe99468f8bcf4ca02990f5e5707b6eee987e30ba`

```dockerfile
```

-	Layers:
	-	`sha256:a3fd8a7e9bd8c7cc8136dd8a0b03acadbe690dee5846be230a79f4f507fa9b1c`  
		Last Modified: Wed, 16 Dec 2026 02:53:52 GMT  
		Size: 53.2 MB (53217783 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f1fda75c97e87e9e565a101602154ad3557e0bd40fb1361fa4d8aeca0ca4949`  
		Last Modified: Wed, 16 Dec 2026 02:53:49 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:d9bb2d5f36af5168599bd3b20686b31ab0cae5a43a24d2800464310749ce7f09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **700.1 MB (700096999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cdebc30ac183146be52153d152367bc4b70497e0b671b070666d9ea7182df3d8`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:49:15 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:49:15 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:49:15 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:49:15 GMT
ARG TARGETARCH=arm64
# Wed, 16 Dec 2026 02:49:15 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:49:22 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
ENV ODOO_VERSION=19.0
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Wed, 16 Dec 2026 02:53:53 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:53:53 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:53:53 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:53:53 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
USER odoo
# Wed, 16 Dec 2026 02:53:53 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:53:53 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a00d858a3f9fdd92a9bcf315a4cbc0ec3e77f9ddb33756d47ef6a3cb8e2db3e0`  
		Last Modified: Wed, 16 Dec 2026 02:55:53 GMT  
		Size: 236.2 MB (236199295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbb8a0cb70a730da764fb5d71d13a38de0c39b4ff444d7f75c067216368620e`  
		Last Modified: Wed, 16 Dec 2026 02:55:46 GMT  
		Size: 14.2 MB (14206320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a2d8dab307c6495b80fdb4955fa23b17cc3b4cfc11e6c39a04610ad61d5675a`  
		Last Modified: Wed, 16 Dec 2026 02:55:44 GMT  
		Size: 883.0 KB (882992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c2378d1f25a773936908bd1fcc733cfc41d9fa5b2e88607d520007b3b1c6dc`  
		Last Modified: Wed, 16 Dec 2026 02:55:56 GMT  
		Size: 419.8 MB (419837929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39661217e7d728c3df714faf450ecba8f203b2a34365a85a97bd012d94465b56`  
		Last Modified: Wed, 16 Dec 2026 02:55:46 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c73754d48002134ec53f82a367d39611b50e482538177b5da6e6ef1a9602e0a`  
		Last Modified: Wed, 16 Dec 2026 02:55:47 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f200c0e563f094e063b5ac606adcddab23e135652feb01bef40f2851d7a8a10`  
		Last Modified: Wed, 16 Dec 2026 02:55:47 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dcb6743aac05ba9b17286c65791bef250626086ddb9894e382baeb0986eaa82`  
		Last Modified: Wed, 16 Dec 2026 02:55:48 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:662a91c45d380810e135d8c55917dd8998c65fdb8a7f403ebe6a17284143043c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53252404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fe443f8c1a85eb727deb24bba15af0d21a09bfb492cabb5786ee44a97f2c545`

```dockerfile
```

-	Layers:
	-	`sha256:07baf34f469c5d5692811a170fffdd386dac81c89a102f50815791c3427054c9`  
		Last Modified: Wed, 16 Dec 2026 02:55:48 GMT  
		Size: 53.2 MB (53225055 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:92aa76e64840b036caedf8175e92c2ad12e17ee31248f3f672ee10381696752e`  
		Last Modified: Wed, 16 Dec 2026 02:55:44 GMT  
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
$ docker pull odoo@sha256:cf790ba0f279cfc6bbbd2dd1400219170ca8592ddd15be1978bd9319e0e501ab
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
$ docker pull odoo@sha256:739e150d5208139b300cd43133fd7b8520a2d6a8adbe80bc56383422cbfc3f52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **703.6 MB (703611824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4158e4639bab61ba0b949318c0cdeac71cdf205487a15470496fd70ff410851f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:51 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:47:51 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:47:51 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:47:51 GMT
ARG TARGETARCH=amd64
# Wed, 16 Dec 2026 02:47:51 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:47:56 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:53 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:53 GMT
ENV ODOO_VERSION=19.0
# Wed, 16 Dec 2026 02:50:53 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:50:53 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Wed, 16 Dec 2026 02:52:17 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:52:18 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:52:18 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:52:18 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:52:18 GMT
USER odoo
# Wed, 16 Dec 2026 02:52:18 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:52:18 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58cb7f673da81bb94069cf42018ef799119adc063eafca402fb3ed0949c7f84e`  
		Last Modified: Wed, 16 Dec 2026 02:53:58 GMT  
		Size: 238.7 MB (238735821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474077cd37d7afb62b7585a5dd30051353a8b530a56c9fd5f60124d1728fd6bd`  
		Last Modified: Wed, 16 Dec 2026 02:53:50 GMT  
		Size: 14.2 MB (14228501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbfe8274f772ac9b944ea23177877cc8c645c675d324f79369f9c3ea84c77c20`  
		Last Modified: Wed, 16 Dec 2026 02:53:49 GMT  
		Size: 883.0 KB (882950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be4eefc09e68075e3198d786bb2c77c3555c0800b6060a22f07e17cd6406ec93`  
		Last Modified: Wed, 16 Dec 2026 02:54:01 GMT  
		Size: 420.0 MB (419965981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4256a0fdb653baa277a3c58ca008497687816e123f8049749cc6eadf7208bb12`  
		Last Modified: Wed, 16 Dec 2026 02:53:51 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ad82723c7a703e60a7469630d9a7331b01fc4ed7b47cf14b230fb8e79d3548f`  
		Last Modified: Wed, 16 Dec 2026 02:53:52 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39fc5a9d369df6d4741a3c48ee1596eb8e5aac17a6df2465eb0c8bbf924da2cd`  
		Last Modified: Wed, 16 Dec 2026 02:53:52 GMT  
		Size: 595.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72b98704875a4c108d0cdfba6e2d2f41cf6eb7a46db5e29b8eaddf42b6c5c75d`  
		Last Modified: Wed, 16 Dec 2026 02:53:53 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:c7720ffa9ae07e3a8deea24934badbe3ba945d1a369a93fa06d0510fc1ecea46
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.2 MB (53244980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81ba8d95dacd6d0c599fad64fe99468f8bcf4ca02990f5e5707b6eee987e30ba`

```dockerfile
```

-	Layers:
	-	`sha256:a3fd8a7e9bd8c7cc8136dd8a0b03acadbe690dee5846be230a79f4f507fa9b1c`  
		Last Modified: Wed, 16 Dec 2026 02:53:52 GMT  
		Size: 53.2 MB (53217783 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f1fda75c97e87e9e565a101602154ad3557e0bd40fb1361fa4d8aeca0ca4949`  
		Last Modified: Wed, 16 Dec 2026 02:53:49 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0-20261215` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:d9bb2d5f36af5168599bd3b20686b31ab0cae5a43a24d2800464310749ce7f09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **700.1 MB (700096999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cdebc30ac183146be52153d152367bc4b70497e0b671b070666d9ea7182df3d8`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:49:15 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:49:15 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:49:15 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:49:15 GMT
ARG TARGETARCH=arm64
# Wed, 16 Dec 2026 02:49:15 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:49:22 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
ENV ODOO_VERSION=19.0
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Wed, 16 Dec 2026 02:53:53 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:53:53 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:53:53 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:53:53 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:53:53 GMT
USER odoo
# Wed, 16 Dec 2026 02:53:53 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:53:53 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a00d858a3f9fdd92a9bcf315a4cbc0ec3e77f9ddb33756d47ef6a3cb8e2db3e0`  
		Last Modified: Wed, 16 Dec 2026 02:55:53 GMT  
		Size: 236.2 MB (236199295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbb8a0cb70a730da764fb5d71d13a38de0c39b4ff444d7f75c067216368620e`  
		Last Modified: Wed, 16 Dec 2026 02:55:46 GMT  
		Size: 14.2 MB (14206320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a2d8dab307c6495b80fdb4955fa23b17cc3b4cfc11e6c39a04610ad61d5675a`  
		Last Modified: Wed, 16 Dec 2026 02:55:44 GMT  
		Size: 883.0 KB (882992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c2378d1f25a773936908bd1fcc733cfc41d9fa5b2e88607d520007b3b1c6dc`  
		Last Modified: Wed, 16 Dec 2026 02:55:56 GMT  
		Size: 419.8 MB (419837929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39661217e7d728c3df714faf450ecba8f203b2a34365a85a97bd012d94465b56`  
		Last Modified: Wed, 16 Dec 2026 02:55:46 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c73754d48002134ec53f82a367d39611b50e482538177b5da6e6ef1a9602e0a`  
		Last Modified: Wed, 16 Dec 2026 02:55:47 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f200c0e563f094e063b5ac606adcddab23e135652feb01bef40f2851d7a8a10`  
		Last Modified: Wed, 16 Dec 2026 02:55:47 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dcb6743aac05ba9b17286c65791bef250626086ddb9894e382baeb0986eaa82`  
		Last Modified: Wed, 16 Dec 2026 02:55:48 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:662a91c45d380810e135d8c55917dd8998c65fdb8a7f403ebe6a17284143043c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53252404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fe443f8c1a85eb727deb24bba15af0d21a09bfb492cabb5786ee44a97f2c545`

```dockerfile
```

-	Layers:
	-	`sha256:07baf34f469c5d5692811a170fffdd386dac81c89a102f50815791c3427054c9`  
		Last Modified: Wed, 16 Dec 2026 02:55:48 GMT  
		Size: 53.2 MB (53225055 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:92aa76e64840b036caedf8175e92c2ad12e17ee31248f3f672ee10381696752e`  
		Last Modified: Wed, 16 Dec 2026 02:55:44 GMT  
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
$ docker pull odoo@sha256:51ecf7a2c255217ccb1444afc01f638cd6f74616342ed218f22f74f7d4ff6d74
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
$ docker pull odoo@sha256:fe3c4dbcd6d6c299103ad9b1c10ef8c309e6faf8b537c1ad7a7a7c6754451fa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **815.1 MB (815087256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44b1c5158943d61c44f71375a8606aa8867ca54d025289f5cff2eba3c1b654d5`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:52 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:47:52 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:47:52 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:47:52 GMT
ARG TARGETARCH=amd64
# Wed, 16 Dec 2026 02:47:52 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:47:58 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:56 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:56 GMT
ENV ODOO_VERSION=20.0
# Wed, 16 Dec 2026 02:50:56 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:50:56 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Wed, 16 Dec 2026 02:52:29 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:52:30 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:52:30 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:52:30 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
USER odoo
# Wed, 16 Dec 2026 02:52:30 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:52:30 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b946330e8e8f7942b4a4c05a07ccdc7ae01d10c6f5dcd0fa5e9eaf3a1ed3f2bc`  
		Last Modified: Wed, 16 Dec 2026 02:54:31 GMT  
		Size: 238.7 MB (238736063 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a37e0a8b7662957cc8287a5a794fa836ae21c2c7a04abeb8097c26a59fd9cc4`  
		Last Modified: Wed, 16 Dec 2026 02:54:22 GMT  
		Size: 14.2 MB (14228450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:179bcfa35161d76f79bc1c8cfaa0912ff80f5da757c442c61d5899205148f8ad`  
		Last Modified: Wed, 16 Dec 2026 02:54:21 GMT  
		Size: 883.0 KB (883011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec21922c11860a7f0f5d2c85698c1aae9e56f20addb4633ecf49586e293204c3`  
		Last Modified: Wed, 16 Dec 2026 02:54:36 GMT  
		Size: 531.4 MB (531441142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9690937ed001fac39699cd975b2ee500542b91471aaf85c60e0506acb0988196`  
		Last Modified: Wed, 16 Dec 2026 02:54:22 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b720ee341fd7d37b4e50fb87a477aa04368d4b537cb1f421d7c4e530033fd2c3`  
		Last Modified: Wed, 16 Dec 2026 02:54:23 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbce11315fbfc75f7888fdc9e495b7bbf448e00ba39306199efa24ab6e8236c0`  
		Last Modified: Wed, 16 Dec 2026 02:54:24 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:268b389b6d794a1137561080f94642cda4f46342dc9fb42815499d8d016f7ed2`  
		Last Modified: Wed, 16 Dec 2026 02:54:25 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:fd28e5dc29542c12e6c12675ed084ce014f8ada8fb75767de48029a588d6e656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56630263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bf989a1bf7c713813b52b698226c5979f7562a354507e41b6c377e11802975d`

```dockerfile
```

-	Layers:
	-	`sha256:b1eae476a6ea9ecc99b094bcd7c09d962b3d9d0ee75fd61015e902b4e6bd0d11`  
		Last Modified: Wed, 16 Dec 2026 02:54:25 GMT  
		Size: 56.6 MB (56602772 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ce405c2c9f060427954fa11f5fe50c355caef977a676dea6e43a0fcb7f5cc2db`  
		Last Modified: Wed, 16 Dec 2026 02:54:21 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:7b224829fe7e9f4097fc4ee50d5fb4e8c4b9b5d8f5c4fcf06b683a8e40ede320
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **811.6 MB (811556501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7c71cd564a40a88ecb6a22e97463d1d70b93e502f3cb0449958ca13c0e92e9c`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:49:15 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:49:15 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:49:15 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:49:15 GMT
ARG TARGETARCH=arm64
# Wed, 16 Dec 2026 02:49:15 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:49:22 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
ENV ODOO_VERSION=20.0
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Wed, 16 Dec 2026 02:53:56 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:53:56 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:53:56 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:53:57 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:53:57 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:53:57 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
USER odoo
# Wed, 16 Dec 2026 02:53:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:53:57 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ed4ec6462c5d6249b3bcf51e501f35e09bc2936828a3e040afb4a80d3606f0f`  
		Last Modified: Wed, 16 Dec 2026 02:56:16 GMT  
		Size: 236.2 MB (236200060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:543cd4b1ca9baf11452736a1ded9235f85586369d1e42d6cc5608d468392697d`  
		Last Modified: Wed, 16 Dec 2026 02:56:07 GMT  
		Size: 14.2 MB (14206279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de558d05f5159fbb41b65ef369a974f61cd523422690f0a0e3a28911e41563d3`  
		Last Modified: Wed, 16 Dec 2026 02:56:06 GMT  
		Size: 883.0 KB (883042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7911bde1b26f2b7d116b82c0fcf019da0185a21fe81aaae0d4738f4dcf359c3`  
		Last Modified: Wed, 16 Dec 2026 02:56:24 GMT  
		Size: 531.3 MB (531296636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dead6a5ffb90e3eaadd3d578d8ba9c02198c4bd268a320f4b6d7e5c8a3bb8851`  
		Last Modified: Wed, 16 Dec 2026 02:56:07 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b505e88b0294d2e0e6ed7f39affe1805645aff95c3a9edd92de7e6ffbb445bc0`  
		Last Modified: Wed, 16 Dec 2026 02:56:08 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05b2cd9669aca09fb6b1635d787433f6c1d98d988066fb7a0133af530694845b`  
		Last Modified: Wed, 16 Dec 2026 02:56:08 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dfa481ebc26166df7b9c86b09d285c6a8082c2037d8b0b8c676606f23db6ef4`  
		Last Modified: Wed, 16 Dec 2026 02:56:10 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:640bb5bccc2138ee2efaaef8971c9b3b2ebe0de9d85c15b9b7a32471339cd17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56637711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9378cecca2b18fc42b0bd91244483957c3fae4aec98b0857c8beaba2e59783c3`

```dockerfile
```

-	Layers:
	-	`sha256:863dbfc6d95e81b523d5459de216ac55d82caa7543f461bbd960bdc13e5a0b0c`  
		Last Modified: Wed, 16 Dec 2026 02:56:09 GMT  
		Size: 56.6 MB (56610056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aefc951dfa1c4923a43981e66ea7c8223aecd6c1082d36124bbc8cb993d9eeb3`  
		Last Modified: Wed, 16 Dec 2026 02:56:06 GMT  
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
$ docker pull odoo@sha256:51ecf7a2c255217ccb1444afc01f638cd6f74616342ed218f22f74f7d4ff6d74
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
$ docker pull odoo@sha256:fe3c4dbcd6d6c299103ad9b1c10ef8c309e6faf8b537c1ad7a7a7c6754451fa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **815.1 MB (815087256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44b1c5158943d61c44f71375a8606aa8867ca54d025289f5cff2eba3c1b654d5`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:52 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:47:52 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:47:52 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:47:52 GMT
ARG TARGETARCH=amd64
# Wed, 16 Dec 2026 02:47:52 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:47:58 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:56 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:56 GMT
ENV ODOO_VERSION=20.0
# Wed, 16 Dec 2026 02:50:56 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:50:56 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Wed, 16 Dec 2026 02:52:29 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:52:30 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:52:30 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:52:30 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
USER odoo
# Wed, 16 Dec 2026 02:52:30 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:52:30 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b946330e8e8f7942b4a4c05a07ccdc7ae01d10c6f5dcd0fa5e9eaf3a1ed3f2bc`  
		Last Modified: Wed, 16 Dec 2026 02:54:31 GMT  
		Size: 238.7 MB (238736063 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a37e0a8b7662957cc8287a5a794fa836ae21c2c7a04abeb8097c26a59fd9cc4`  
		Last Modified: Wed, 16 Dec 2026 02:54:22 GMT  
		Size: 14.2 MB (14228450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:179bcfa35161d76f79bc1c8cfaa0912ff80f5da757c442c61d5899205148f8ad`  
		Last Modified: Wed, 16 Dec 2026 02:54:21 GMT  
		Size: 883.0 KB (883011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec21922c11860a7f0f5d2c85698c1aae9e56f20addb4633ecf49586e293204c3`  
		Last Modified: Wed, 16 Dec 2026 02:54:36 GMT  
		Size: 531.4 MB (531441142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9690937ed001fac39699cd975b2ee500542b91471aaf85c60e0506acb0988196`  
		Last Modified: Wed, 16 Dec 2026 02:54:22 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b720ee341fd7d37b4e50fb87a477aa04368d4b537cb1f421d7c4e530033fd2c3`  
		Last Modified: Wed, 16 Dec 2026 02:54:23 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbce11315fbfc75f7888fdc9e495b7bbf448e00ba39306199efa24ab6e8236c0`  
		Last Modified: Wed, 16 Dec 2026 02:54:24 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:268b389b6d794a1137561080f94642cda4f46342dc9fb42815499d8d016f7ed2`  
		Last Modified: Wed, 16 Dec 2026 02:54:25 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:fd28e5dc29542c12e6c12675ed084ce014f8ada8fb75767de48029a588d6e656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56630263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bf989a1bf7c713813b52b698226c5979f7562a354507e41b6c377e11802975d`

```dockerfile
```

-	Layers:
	-	`sha256:b1eae476a6ea9ecc99b094bcd7c09d962b3d9d0ee75fd61015e902b4e6bd0d11`  
		Last Modified: Wed, 16 Dec 2026 02:54:25 GMT  
		Size: 56.6 MB (56602772 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ce405c2c9f060427954fa11f5fe50c355caef977a676dea6e43a0fcb7f5cc2db`  
		Last Modified: Wed, 16 Dec 2026 02:54:21 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:7b224829fe7e9f4097fc4ee50d5fb4e8c4b9b5d8f5c4fcf06b683a8e40ede320
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **811.6 MB (811556501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7c71cd564a40a88ecb6a22e97463d1d70b93e502f3cb0449958ca13c0e92e9c`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:49:15 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:49:15 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:49:15 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:49:15 GMT
ARG TARGETARCH=arm64
# Wed, 16 Dec 2026 02:49:15 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:49:22 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
ENV ODOO_VERSION=20.0
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Wed, 16 Dec 2026 02:53:56 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:53:56 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:53:56 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:53:57 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:53:57 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:53:57 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
USER odoo
# Wed, 16 Dec 2026 02:53:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:53:57 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ed4ec6462c5d6249b3bcf51e501f35e09bc2936828a3e040afb4a80d3606f0f`  
		Last Modified: Wed, 16 Dec 2026 02:56:16 GMT  
		Size: 236.2 MB (236200060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:543cd4b1ca9baf11452736a1ded9235f85586369d1e42d6cc5608d468392697d`  
		Last Modified: Wed, 16 Dec 2026 02:56:07 GMT  
		Size: 14.2 MB (14206279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de558d05f5159fbb41b65ef369a974f61cd523422690f0a0e3a28911e41563d3`  
		Last Modified: Wed, 16 Dec 2026 02:56:06 GMT  
		Size: 883.0 KB (883042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7911bde1b26f2b7d116b82c0fcf019da0185a21fe81aaae0d4738f4dcf359c3`  
		Last Modified: Wed, 16 Dec 2026 02:56:24 GMT  
		Size: 531.3 MB (531296636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dead6a5ffb90e3eaadd3d578d8ba9c02198c4bd268a320f4b6d7e5c8a3bb8851`  
		Last Modified: Wed, 16 Dec 2026 02:56:07 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b505e88b0294d2e0e6ed7f39affe1805645aff95c3a9edd92de7e6ffbb445bc0`  
		Last Modified: Wed, 16 Dec 2026 02:56:08 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05b2cd9669aca09fb6b1635d787433f6c1d98d988066fb7a0133af530694845b`  
		Last Modified: Wed, 16 Dec 2026 02:56:08 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dfa481ebc26166df7b9c86b09d285c6a8082c2037d8b0b8c676606f23db6ef4`  
		Last Modified: Wed, 16 Dec 2026 02:56:10 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:640bb5bccc2138ee2efaaef8971c9b3b2ebe0de9d85c15b9b7a32471339cd17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56637711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9378cecca2b18fc42b0bd91244483957c3fae4aec98b0857c8beaba2e59783c3`

```dockerfile
```

-	Layers:
	-	`sha256:863dbfc6d95e81b523d5459de216ac55d82caa7543f461bbd960bdc13e5a0b0c`  
		Last Modified: Wed, 16 Dec 2026 02:56:09 GMT  
		Size: 56.6 MB (56610056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aefc951dfa1c4923a43981e66ea7c8223aecd6c1082d36124bbc8cb993d9eeb3`  
		Last Modified: Wed, 16 Dec 2026 02:56:06 GMT  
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
$ docker pull odoo@sha256:51ecf7a2c255217ccb1444afc01f638cd6f74616342ed218f22f74f7d4ff6d74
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
$ docker pull odoo@sha256:fe3c4dbcd6d6c299103ad9b1c10ef8c309e6faf8b537c1ad7a7a7c6754451fa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **815.1 MB (815087256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44b1c5158943d61c44f71375a8606aa8867ca54d025289f5cff2eba3c1b654d5`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:52 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:47:52 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:47:52 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:47:52 GMT
ARG TARGETARCH=amd64
# Wed, 16 Dec 2026 02:47:52 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:47:58 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:56 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:56 GMT
ENV ODOO_VERSION=20.0
# Wed, 16 Dec 2026 02:50:56 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:50:56 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Wed, 16 Dec 2026 02:52:29 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:52:30 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:52:30 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:52:30 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
USER odoo
# Wed, 16 Dec 2026 02:52:30 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:52:30 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b946330e8e8f7942b4a4c05a07ccdc7ae01d10c6f5dcd0fa5e9eaf3a1ed3f2bc`  
		Last Modified: Wed, 16 Dec 2026 02:54:31 GMT  
		Size: 238.7 MB (238736063 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a37e0a8b7662957cc8287a5a794fa836ae21c2c7a04abeb8097c26a59fd9cc4`  
		Last Modified: Wed, 16 Dec 2026 02:54:22 GMT  
		Size: 14.2 MB (14228450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:179bcfa35161d76f79bc1c8cfaa0912ff80f5da757c442c61d5899205148f8ad`  
		Last Modified: Wed, 16 Dec 2026 02:54:21 GMT  
		Size: 883.0 KB (883011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec21922c11860a7f0f5d2c85698c1aae9e56f20addb4633ecf49586e293204c3`  
		Last Modified: Wed, 16 Dec 2026 02:54:36 GMT  
		Size: 531.4 MB (531441142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9690937ed001fac39699cd975b2ee500542b91471aaf85c60e0506acb0988196`  
		Last Modified: Wed, 16 Dec 2026 02:54:22 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b720ee341fd7d37b4e50fb87a477aa04368d4b537cb1f421d7c4e530033fd2c3`  
		Last Modified: Wed, 16 Dec 2026 02:54:23 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbce11315fbfc75f7888fdc9e495b7bbf448e00ba39306199efa24ab6e8236c0`  
		Last Modified: Wed, 16 Dec 2026 02:54:24 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:268b389b6d794a1137561080f94642cda4f46342dc9fb42815499d8d016f7ed2`  
		Last Modified: Wed, 16 Dec 2026 02:54:25 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:fd28e5dc29542c12e6c12675ed084ce014f8ada8fb75767de48029a588d6e656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56630263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bf989a1bf7c713813b52b698226c5979f7562a354507e41b6c377e11802975d`

```dockerfile
```

-	Layers:
	-	`sha256:b1eae476a6ea9ecc99b094bcd7c09d962b3d9d0ee75fd61015e902b4e6bd0d11`  
		Last Modified: Wed, 16 Dec 2026 02:54:25 GMT  
		Size: 56.6 MB (56602772 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ce405c2c9f060427954fa11f5fe50c355caef977a676dea6e43a0fcb7f5cc2db`  
		Last Modified: Wed, 16 Dec 2026 02:54:21 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0-20261215` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:7b224829fe7e9f4097fc4ee50d5fb4e8c4b9b5d8f5c4fcf06b683a8e40ede320
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **811.6 MB (811556501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7c71cd564a40a88ecb6a22e97463d1d70b93e502f3cb0449958ca13c0e92e9c`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:49:15 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:49:15 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:49:15 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:49:15 GMT
ARG TARGETARCH=arm64
# Wed, 16 Dec 2026 02:49:15 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:49:22 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
ENV ODOO_VERSION=20.0
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Wed, 16 Dec 2026 02:53:56 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:53:56 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:53:56 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:53:57 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:53:57 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:53:57 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
USER odoo
# Wed, 16 Dec 2026 02:53:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:53:57 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ed4ec6462c5d6249b3bcf51e501f35e09bc2936828a3e040afb4a80d3606f0f`  
		Last Modified: Wed, 16 Dec 2026 02:56:16 GMT  
		Size: 236.2 MB (236200060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:543cd4b1ca9baf11452736a1ded9235f85586369d1e42d6cc5608d468392697d`  
		Last Modified: Wed, 16 Dec 2026 02:56:07 GMT  
		Size: 14.2 MB (14206279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de558d05f5159fbb41b65ef369a974f61cd523422690f0a0e3a28911e41563d3`  
		Last Modified: Wed, 16 Dec 2026 02:56:06 GMT  
		Size: 883.0 KB (883042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7911bde1b26f2b7d116b82c0fcf019da0185a21fe81aaae0d4738f4dcf359c3`  
		Last Modified: Wed, 16 Dec 2026 02:56:24 GMT  
		Size: 531.3 MB (531296636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dead6a5ffb90e3eaadd3d578d8ba9c02198c4bd268a320f4b6d7e5c8a3bb8851`  
		Last Modified: Wed, 16 Dec 2026 02:56:07 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b505e88b0294d2e0e6ed7f39affe1805645aff95c3a9edd92de7e6ffbb445bc0`  
		Last Modified: Wed, 16 Dec 2026 02:56:08 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05b2cd9669aca09fb6b1635d787433f6c1d98d988066fb7a0133af530694845b`  
		Last Modified: Wed, 16 Dec 2026 02:56:08 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dfa481ebc26166df7b9c86b09d285c6a8082c2037d8b0b8c676606f23db6ef4`  
		Last Modified: Wed, 16 Dec 2026 02:56:10 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:640bb5bccc2138ee2efaaef8971c9b3b2ebe0de9d85c15b9b7a32471339cd17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56637711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9378cecca2b18fc42b0bd91244483957c3fae4aec98b0857c8beaba2e59783c3`

```dockerfile
```

-	Layers:
	-	`sha256:863dbfc6d95e81b523d5459de216ac55d82caa7543f461bbd960bdc13e5a0b0c`  
		Last Modified: Wed, 16 Dec 2026 02:56:09 GMT  
		Size: 56.6 MB (56610056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aefc951dfa1c4923a43981e66ea7c8223aecd6c1082d36124bbc8cb993d9eeb3`  
		Last Modified: Wed, 16 Dec 2026 02:56:06 GMT  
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
$ docker pull odoo@sha256:51ecf7a2c255217ccb1444afc01f638cd6f74616342ed218f22f74f7d4ff6d74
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
$ docker pull odoo@sha256:fe3c4dbcd6d6c299103ad9b1c10ef8c309e6faf8b537c1ad7a7a7c6754451fa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **815.1 MB (815087256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44b1c5158943d61c44f71375a8606aa8867ca54d025289f5cff2eba3c1b654d5`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:52 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:47:52 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:47:52 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:47:52 GMT
ARG TARGETARCH=amd64
# Wed, 16 Dec 2026 02:47:52 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:47:58 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:56 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:56 GMT
ENV ODOO_VERSION=20.0
# Wed, 16 Dec 2026 02:50:56 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:50:56 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Wed, 16 Dec 2026 02:52:29 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:52:30 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:52:30 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:52:30 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
USER odoo
# Wed, 16 Dec 2026 02:52:30 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:52:30 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b946330e8e8f7942b4a4c05a07ccdc7ae01d10c6f5dcd0fa5e9eaf3a1ed3f2bc`  
		Last Modified: Wed, 16 Dec 2026 02:54:31 GMT  
		Size: 238.7 MB (238736063 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a37e0a8b7662957cc8287a5a794fa836ae21c2c7a04abeb8097c26a59fd9cc4`  
		Last Modified: Wed, 16 Dec 2026 02:54:22 GMT  
		Size: 14.2 MB (14228450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:179bcfa35161d76f79bc1c8cfaa0912ff80f5da757c442c61d5899205148f8ad`  
		Last Modified: Wed, 16 Dec 2026 02:54:21 GMT  
		Size: 883.0 KB (883011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec21922c11860a7f0f5d2c85698c1aae9e56f20addb4633ecf49586e293204c3`  
		Last Modified: Wed, 16 Dec 2026 02:54:36 GMT  
		Size: 531.4 MB (531441142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9690937ed001fac39699cd975b2ee500542b91471aaf85c60e0506acb0988196`  
		Last Modified: Wed, 16 Dec 2026 02:54:22 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b720ee341fd7d37b4e50fb87a477aa04368d4b537cb1f421d7c4e530033fd2c3`  
		Last Modified: Wed, 16 Dec 2026 02:54:23 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbce11315fbfc75f7888fdc9e495b7bbf448e00ba39306199efa24ab6e8236c0`  
		Last Modified: Wed, 16 Dec 2026 02:54:24 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:268b389b6d794a1137561080f94642cda4f46342dc9fb42815499d8d016f7ed2`  
		Last Modified: Wed, 16 Dec 2026 02:54:25 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:fd28e5dc29542c12e6c12675ed084ce014f8ada8fb75767de48029a588d6e656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56630263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bf989a1bf7c713813b52b698226c5979f7562a354507e41b6c377e11802975d`

```dockerfile
```

-	Layers:
	-	`sha256:b1eae476a6ea9ecc99b094bcd7c09d962b3d9d0ee75fd61015e902b4e6bd0d11`  
		Last Modified: Wed, 16 Dec 2026 02:54:25 GMT  
		Size: 56.6 MB (56602772 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ce405c2c9f060427954fa11f5fe50c355caef977a676dea6e43a0fcb7f5cc2db`  
		Last Modified: Wed, 16 Dec 2026 02:54:21 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:latest` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:7b224829fe7e9f4097fc4ee50d5fb4e8c4b9b5d8f5c4fcf06b683a8e40ede320
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **811.6 MB (811556501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7c71cd564a40a88ecb6a22e97463d1d70b93e502f3cb0449958ca13c0e92e9c`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:49:15 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:49:15 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:49:15 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:49:15 GMT
ARG TARGETARCH=arm64
# Wed, 16 Dec 2026 02:49:15 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:49:22 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
ENV ODOO_VERSION=20.0
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Wed, 16 Dec 2026 02:53:56 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:53:56 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:53:56 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:53:57 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:53:57 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:53:57 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
USER odoo
# Wed, 16 Dec 2026 02:53:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:53:57 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ed4ec6462c5d6249b3bcf51e501f35e09bc2936828a3e040afb4a80d3606f0f`  
		Last Modified: Wed, 16 Dec 2026 02:56:16 GMT  
		Size: 236.2 MB (236200060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:543cd4b1ca9baf11452736a1ded9235f85586369d1e42d6cc5608d468392697d`  
		Last Modified: Wed, 16 Dec 2026 02:56:07 GMT  
		Size: 14.2 MB (14206279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de558d05f5159fbb41b65ef369a974f61cd523422690f0a0e3a28911e41563d3`  
		Last Modified: Wed, 16 Dec 2026 02:56:06 GMT  
		Size: 883.0 KB (883042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7911bde1b26f2b7d116b82c0fcf019da0185a21fe81aaae0d4738f4dcf359c3`  
		Last Modified: Wed, 16 Dec 2026 02:56:24 GMT  
		Size: 531.3 MB (531296636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dead6a5ffb90e3eaadd3d578d8ba9c02198c4bd268a320f4b6d7e5c8a3bb8851`  
		Last Modified: Wed, 16 Dec 2026 02:56:07 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b505e88b0294d2e0e6ed7f39affe1805645aff95c3a9edd92de7e6ffbb445bc0`  
		Last Modified: Wed, 16 Dec 2026 02:56:08 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05b2cd9669aca09fb6b1635d787433f6c1d98d988066fb7a0133af530694845b`  
		Last Modified: Wed, 16 Dec 2026 02:56:08 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dfa481ebc26166df7b9c86b09d285c6a8082c2037d8b0b8c676606f23db6ef4`  
		Last Modified: Wed, 16 Dec 2026 02:56:10 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:640bb5bccc2138ee2efaaef8971c9b3b2ebe0de9d85c15b9b7a32471339cd17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56637711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9378cecca2b18fc42b0bd91244483957c3fae4aec98b0857c8beaba2e59783c3`

```dockerfile
```

-	Layers:
	-	`sha256:863dbfc6d95e81b523d5459de216ac55d82caa7543f461bbd960bdc13e5a0b0c`  
		Last Modified: Wed, 16 Dec 2026 02:56:09 GMT  
		Size: 56.6 MB (56610056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aefc951dfa1c4923a43981e66ea7c8223aecd6c1082d36124bbc8cb993d9eeb3`  
		Last Modified: Wed, 16 Dec 2026 02:56:06 GMT  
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
