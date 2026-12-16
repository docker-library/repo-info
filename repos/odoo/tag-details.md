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
$ docker pull odoo@sha256:e8a19805ceb349f5b0755516a49adb367b95e40be1f479dd49a5c431c632a2aa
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
$ docker pull odoo@sha256:3d8ca8a97923f60adb7be7fa68d4aeaf42fb38c96e8e7e3d79a245ca02d41d88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.6 MB (695642460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06d91c6b0c4c3749b5d8f4650305c0b9f341c4d65bf4a8a51a7b5a6b5be44f31`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:56:08 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 04:56:08 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 04:56:08 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 04:56:08 GMT
ARG TARGETARCH=ppc64le
# Wed, 16 Dec 2026 04:56:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 04:56:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
ENV ODOO_VERSION=18.0
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Wed, 16 Dec 2026 05:09:12 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 05:09:13 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 05:09:13 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 05:09:14 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 05:09:14 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 05:09:14 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 05:09:14 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 05:09:14 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 05:09:14 GMT
USER odoo
# Wed, 16 Dec 2026 05:09:14 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 05:09:14 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32fca46345f64fb312fb901060466046287d7525bd6f59c3c070b3e356e97c95`  
		Last Modified: Wed, 16 Dec 2026 05:07:00 GMT  
		Size: 249.4 MB (249376871 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b701222c6aa6e568d00634f02e403a17b0c8d9b464cea95c9a72cadf1e207319`  
		Last Modified: Wed, 16 Dec 2026 05:06:50 GMT  
		Size: 17.3 MB (17343220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:518e5cc0ce0b9f1316fa5cf2ed0fadd2a3dfc0d1d02e44380a3140bb1e1fff4b`  
		Last Modified: Wed, 16 Dec 2026 05:06:49 GMT  
		Size: 884.1 KB (884074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dfd68013c2c59037631d00acd38b41f4deeeb9011dc8ce9ee7426fe0a908d56`  
		Last Modified: Wed, 16 Dec 2026 05:12:55 GMT  
		Size: 393.6 MB (393624728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ba8f47b75e4f1399ac4a70ef5052b9f6fc846ce118153f35718f10055a619a4`  
		Last Modified: Wed, 16 Dec 2026 05:12:46 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f97c2512b08596b7645c7dc20f4e097f3b5a76cdf84b2c208d10d281342ace8`  
		Last Modified: Wed, 16 Dec 2026 05:12:46 GMT  
		Size: 554.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b7dd28b13d4b9556d35e97b4bbc620f3723c80288192938d0d2fc7fec3ad603`  
		Last Modified: Wed, 16 Dec 2026 05:12:46 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c1216c977547fbfb9382a952e7324c56664e85e79984216709b34d6494cbeb7`  
		Last Modified: Wed, 16 Dec 2026 05:12:48 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:8e2ca6accfedb61085fdab3ee041aee7737aed903d0c25d66a96402df23c95a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44205577 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c6aeb59faa6daeff8287fc6bce34199d6a31ec19f5ea9a32da046a7c7415f1e`

```dockerfile
```

-	Layers:
	-	`sha256:77199f3f1c81e9711ac0a2eb6d7b3a74d8da34adfe00288218fca3e43bfbf223`  
		Last Modified: Wed, 16 Dec 2026 05:12:49 GMT  
		Size: 44.2 MB (44178324 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a9752ba938ec7e845b93015d30d2f6f2ccdf88b7b56cbcd3f1a9961bbf9ce4e`  
		Last Modified: Wed, 16 Dec 2026 05:12:46 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:18.0`

```console
$ docker pull odoo@sha256:e8a19805ceb349f5b0755516a49adb367b95e40be1f479dd49a5c431c632a2aa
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
$ docker pull odoo@sha256:3d8ca8a97923f60adb7be7fa68d4aeaf42fb38c96e8e7e3d79a245ca02d41d88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.6 MB (695642460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06d91c6b0c4c3749b5d8f4650305c0b9f341c4d65bf4a8a51a7b5a6b5be44f31`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:56:08 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 04:56:08 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 04:56:08 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 04:56:08 GMT
ARG TARGETARCH=ppc64le
# Wed, 16 Dec 2026 04:56:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 04:56:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
ENV ODOO_VERSION=18.0
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Wed, 16 Dec 2026 05:09:12 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 05:09:13 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 05:09:13 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 05:09:14 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 05:09:14 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 05:09:14 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 05:09:14 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 05:09:14 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 05:09:14 GMT
USER odoo
# Wed, 16 Dec 2026 05:09:14 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 05:09:14 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32fca46345f64fb312fb901060466046287d7525bd6f59c3c070b3e356e97c95`  
		Last Modified: Wed, 16 Dec 2026 05:07:00 GMT  
		Size: 249.4 MB (249376871 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b701222c6aa6e568d00634f02e403a17b0c8d9b464cea95c9a72cadf1e207319`  
		Last Modified: Wed, 16 Dec 2026 05:06:50 GMT  
		Size: 17.3 MB (17343220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:518e5cc0ce0b9f1316fa5cf2ed0fadd2a3dfc0d1d02e44380a3140bb1e1fff4b`  
		Last Modified: Wed, 16 Dec 2026 05:06:49 GMT  
		Size: 884.1 KB (884074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dfd68013c2c59037631d00acd38b41f4deeeb9011dc8ce9ee7426fe0a908d56`  
		Last Modified: Wed, 16 Dec 2026 05:12:55 GMT  
		Size: 393.6 MB (393624728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ba8f47b75e4f1399ac4a70ef5052b9f6fc846ce118153f35718f10055a619a4`  
		Last Modified: Wed, 16 Dec 2026 05:12:46 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f97c2512b08596b7645c7dc20f4e097f3b5a76cdf84b2c208d10d281342ace8`  
		Last Modified: Wed, 16 Dec 2026 05:12:46 GMT  
		Size: 554.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b7dd28b13d4b9556d35e97b4bbc620f3723c80288192938d0d2fc7fec3ad603`  
		Last Modified: Wed, 16 Dec 2026 05:12:46 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c1216c977547fbfb9382a952e7324c56664e85e79984216709b34d6494cbeb7`  
		Last Modified: Wed, 16 Dec 2026 05:12:48 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:8e2ca6accfedb61085fdab3ee041aee7737aed903d0c25d66a96402df23c95a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44205577 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c6aeb59faa6daeff8287fc6bce34199d6a31ec19f5ea9a32da046a7c7415f1e`

```dockerfile
```

-	Layers:
	-	`sha256:77199f3f1c81e9711ac0a2eb6d7b3a74d8da34adfe00288218fca3e43bfbf223`  
		Last Modified: Wed, 16 Dec 2026 05:12:49 GMT  
		Size: 44.2 MB (44178324 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a9752ba938ec7e845b93015d30d2f6f2ccdf88b7b56cbcd3f1a9961bbf9ce4e`  
		Last Modified: Wed, 16 Dec 2026 05:12:46 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:18.0-20261215`

```console
$ docker pull odoo@sha256:e8a19805ceb349f5b0755516a49adb367b95e40be1f479dd49a5c431c632a2aa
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
$ docker pull odoo@sha256:3d8ca8a97923f60adb7be7fa68d4aeaf42fb38c96e8e7e3d79a245ca02d41d88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.6 MB (695642460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06d91c6b0c4c3749b5d8f4650305c0b9f341c4d65bf4a8a51a7b5a6b5be44f31`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:56:08 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 04:56:08 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 04:56:08 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 04:56:08 GMT
ARG TARGETARCH=ppc64le
# Wed, 16 Dec 2026 04:56:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 04:56:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
ENV ODOO_VERSION=18.0
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
# Wed, 16 Dec 2026 05:09:12 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 05:09:13 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 05:09:13 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 05:09:14 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=033e283de09d8d44c055ab47c4accd03759a20e9
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 05:09:14 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 05:09:14 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 05:09:14 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 05:09:14 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 05:09:14 GMT
USER odoo
# Wed, 16 Dec 2026 05:09:14 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 05:09:14 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32fca46345f64fb312fb901060466046287d7525bd6f59c3c070b3e356e97c95`  
		Last Modified: Wed, 16 Dec 2026 05:07:00 GMT  
		Size: 249.4 MB (249376871 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b701222c6aa6e568d00634f02e403a17b0c8d9b464cea95c9a72cadf1e207319`  
		Last Modified: Wed, 16 Dec 2026 05:06:50 GMT  
		Size: 17.3 MB (17343220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:518e5cc0ce0b9f1316fa5cf2ed0fadd2a3dfc0d1d02e44380a3140bb1e1fff4b`  
		Last Modified: Wed, 16 Dec 2026 05:06:49 GMT  
		Size: 884.1 KB (884074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dfd68013c2c59037631d00acd38b41f4deeeb9011dc8ce9ee7426fe0a908d56`  
		Last Modified: Wed, 16 Dec 2026 05:12:55 GMT  
		Size: 393.6 MB (393624728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ba8f47b75e4f1399ac4a70ef5052b9f6fc846ce118153f35718f10055a619a4`  
		Last Modified: Wed, 16 Dec 2026 05:12:46 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f97c2512b08596b7645c7dc20f4e097f3b5a76cdf84b2c208d10d281342ace8`  
		Last Modified: Wed, 16 Dec 2026 05:12:46 GMT  
		Size: 554.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b7dd28b13d4b9556d35e97b4bbc620f3723c80288192938d0d2fc7fec3ad603`  
		Last Modified: Wed, 16 Dec 2026 05:12:46 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c1216c977547fbfb9382a952e7324c56664e85e79984216709b34d6494cbeb7`  
		Last Modified: Wed, 16 Dec 2026 05:12:48 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:8e2ca6accfedb61085fdab3ee041aee7737aed903d0c25d66a96402df23c95a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44205577 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c6aeb59faa6daeff8287fc6bce34199d6a31ec19f5ea9a32da046a7c7415f1e`

```dockerfile
```

-	Layers:
	-	`sha256:77199f3f1c81e9711ac0a2eb6d7b3a74d8da34adfe00288218fca3e43bfbf223`  
		Last Modified: Wed, 16 Dec 2026 05:12:49 GMT  
		Size: 44.2 MB (44178324 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a9752ba938ec7e845b93015d30d2f6f2ccdf88b7b56cbcd3f1a9961bbf9ce4e`  
		Last Modified: Wed, 16 Dec 2026 05:12:46 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19`

```console
$ docker pull odoo@sha256:0b0bac1f55c6d36fbad228601eba490ba7ac819d8e08eb8c25221675ebc10de7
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
$ docker pull odoo@sha256:3e4950ec202e2dc0cd1304429f000de92f621a50e55992f5836e361f7526b79f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **722.7 MB (722652133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd225e8f9c9209418162fecd4da6e6da925d5ad27b582ed199110cdb331f7a13`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:56:08 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 04:56:08 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 04:56:08 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 04:56:08 GMT
ARG TARGETARCH=ppc64le
# Wed, 16 Dec 2026 04:56:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 04:56:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
ENV ODOO_VERSION=19.0
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Wed, 16 Dec 2026 05:02:36 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 05:02:37 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 05:02:37 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 05:02:38 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 05:02:38 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 05:02:38 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 05:02:38 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 05:02:38 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 05:02:38 GMT
USER odoo
# Wed, 16 Dec 2026 05:02:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 05:02:38 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32fca46345f64fb312fb901060466046287d7525bd6f59c3c070b3e356e97c95`  
		Last Modified: Wed, 16 Dec 2026 05:07:00 GMT  
		Size: 249.4 MB (249376871 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b701222c6aa6e568d00634f02e403a17b0c8d9b464cea95c9a72cadf1e207319`  
		Last Modified: Wed, 16 Dec 2026 05:06:50 GMT  
		Size: 17.3 MB (17343220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:518e5cc0ce0b9f1316fa5cf2ed0fadd2a3dfc0d1d02e44380a3140bb1e1fff4b`  
		Last Modified: Wed, 16 Dec 2026 05:06:49 GMT  
		Size: 884.1 KB (884074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0897d267129e73db47846c5d317926b565cc67b35c1b18390dc793dc93ecebee`  
		Last Modified: Wed, 16 Dec 2026 05:07:03 GMT  
		Size: 420.6 MB (420634448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfaa619a93b53ac2b43674b5941ef9fe934cf072bdff5b597a3de83c0bd78298`  
		Last Modified: Wed, 16 Dec 2026 05:06:50 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be4498fe284d6a566be9b38d924de5c341074274add70a04c5c4d06dd5e3e779`  
		Last Modified: Wed, 16 Dec 2026 05:06:52 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de25c9de4d47f62fde3064f5c67d3abe49371cf75ed25103367dde7fe8d487d3`  
		Last Modified: Wed, 16 Dec 2026 05:06:52 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b857670e43b15a0ae40fe5978eb31558433dbbe1f78c55f89b46f8108dfa0ec6`  
		Last Modified: Wed, 16 Dec 2026 05:06:53 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:1c5c57c3b4eb9285c41cbc37e9d68bfaf1c2a91eacc40013a1071e778e8ad08d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53253400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c145f87714d4dd0bd519ebbb7a8677afff21a211117698844794ad2607dcdf1`

```dockerfile
```

-	Layers:
	-	`sha256:6b80953999027738aecb7d01480ddb49d738f353d74ce47aa691f3b73c96d860`  
		Last Modified: Wed, 16 Dec 2026 05:06:53 GMT  
		Size: 53.2 MB (53226147 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b21e4c4da5eaf8869f4e2494ee416a8dbb0f3a52073fe987f9b767f57e5f84c4`  
		Last Modified: Wed, 16 Dec 2026 05:06:49 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19.0`

```console
$ docker pull odoo@sha256:0b0bac1f55c6d36fbad228601eba490ba7ac819d8e08eb8c25221675ebc10de7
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
$ docker pull odoo@sha256:3e4950ec202e2dc0cd1304429f000de92f621a50e55992f5836e361f7526b79f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **722.7 MB (722652133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd225e8f9c9209418162fecd4da6e6da925d5ad27b582ed199110cdb331f7a13`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:56:08 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 04:56:08 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 04:56:08 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 04:56:08 GMT
ARG TARGETARCH=ppc64le
# Wed, 16 Dec 2026 04:56:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 04:56:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
ENV ODOO_VERSION=19.0
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Wed, 16 Dec 2026 05:02:36 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 05:02:37 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 05:02:37 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 05:02:38 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 05:02:38 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 05:02:38 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 05:02:38 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 05:02:38 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 05:02:38 GMT
USER odoo
# Wed, 16 Dec 2026 05:02:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 05:02:38 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32fca46345f64fb312fb901060466046287d7525bd6f59c3c070b3e356e97c95`  
		Last Modified: Wed, 16 Dec 2026 05:07:00 GMT  
		Size: 249.4 MB (249376871 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b701222c6aa6e568d00634f02e403a17b0c8d9b464cea95c9a72cadf1e207319`  
		Last Modified: Wed, 16 Dec 2026 05:06:50 GMT  
		Size: 17.3 MB (17343220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:518e5cc0ce0b9f1316fa5cf2ed0fadd2a3dfc0d1d02e44380a3140bb1e1fff4b`  
		Last Modified: Wed, 16 Dec 2026 05:06:49 GMT  
		Size: 884.1 KB (884074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0897d267129e73db47846c5d317926b565cc67b35c1b18390dc793dc93ecebee`  
		Last Modified: Wed, 16 Dec 2026 05:07:03 GMT  
		Size: 420.6 MB (420634448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfaa619a93b53ac2b43674b5941ef9fe934cf072bdff5b597a3de83c0bd78298`  
		Last Modified: Wed, 16 Dec 2026 05:06:50 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be4498fe284d6a566be9b38d924de5c341074274add70a04c5c4d06dd5e3e779`  
		Last Modified: Wed, 16 Dec 2026 05:06:52 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de25c9de4d47f62fde3064f5c67d3abe49371cf75ed25103367dde7fe8d487d3`  
		Last Modified: Wed, 16 Dec 2026 05:06:52 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b857670e43b15a0ae40fe5978eb31558433dbbe1f78c55f89b46f8108dfa0ec6`  
		Last Modified: Wed, 16 Dec 2026 05:06:53 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:1c5c57c3b4eb9285c41cbc37e9d68bfaf1c2a91eacc40013a1071e778e8ad08d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53253400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c145f87714d4dd0bd519ebbb7a8677afff21a211117698844794ad2607dcdf1`

```dockerfile
```

-	Layers:
	-	`sha256:6b80953999027738aecb7d01480ddb49d738f353d74ce47aa691f3b73c96d860`  
		Last Modified: Wed, 16 Dec 2026 05:06:53 GMT  
		Size: 53.2 MB (53226147 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b21e4c4da5eaf8869f4e2494ee416a8dbb0f3a52073fe987f9b767f57e5f84c4`  
		Last Modified: Wed, 16 Dec 2026 05:06:49 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19.0-20261215`

```console
$ docker pull odoo@sha256:0b0bac1f55c6d36fbad228601eba490ba7ac819d8e08eb8c25221675ebc10de7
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
$ docker pull odoo@sha256:3e4950ec202e2dc0cd1304429f000de92f621a50e55992f5836e361f7526b79f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **722.7 MB (722652133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd225e8f9c9209418162fecd4da6e6da925d5ad27b582ed199110cdb331f7a13`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:56:08 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 04:56:08 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 04:56:08 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 04:56:08 GMT
ARG TARGETARCH=ppc64le
# Wed, 16 Dec 2026 04:56:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 04:56:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
ENV ODOO_VERSION=19.0
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
# Wed, 16 Dec 2026 05:02:36 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 05:02:37 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 05:02:37 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 05:02:38 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=0142c785633d568d6e9739aac0f208a60da483d2
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 05:02:38 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 05:02:38 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 05:02:38 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 05:02:38 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 05:02:38 GMT
USER odoo
# Wed, 16 Dec 2026 05:02:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 05:02:38 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32fca46345f64fb312fb901060466046287d7525bd6f59c3c070b3e356e97c95`  
		Last Modified: Wed, 16 Dec 2026 05:07:00 GMT  
		Size: 249.4 MB (249376871 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b701222c6aa6e568d00634f02e403a17b0c8d9b464cea95c9a72cadf1e207319`  
		Last Modified: Wed, 16 Dec 2026 05:06:50 GMT  
		Size: 17.3 MB (17343220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:518e5cc0ce0b9f1316fa5cf2ed0fadd2a3dfc0d1d02e44380a3140bb1e1fff4b`  
		Last Modified: Wed, 16 Dec 2026 05:06:49 GMT  
		Size: 884.1 KB (884074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0897d267129e73db47846c5d317926b565cc67b35c1b18390dc793dc93ecebee`  
		Last Modified: Wed, 16 Dec 2026 05:07:03 GMT  
		Size: 420.6 MB (420634448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfaa619a93b53ac2b43674b5941ef9fe934cf072bdff5b597a3de83c0bd78298`  
		Last Modified: Wed, 16 Dec 2026 05:06:50 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be4498fe284d6a566be9b38d924de5c341074274add70a04c5c4d06dd5e3e779`  
		Last Modified: Wed, 16 Dec 2026 05:06:52 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de25c9de4d47f62fde3064f5c67d3abe49371cf75ed25103367dde7fe8d487d3`  
		Last Modified: Wed, 16 Dec 2026 05:06:52 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b857670e43b15a0ae40fe5978eb31558433dbbe1f78c55f89b46f8108dfa0ec6`  
		Last Modified: Wed, 16 Dec 2026 05:06:53 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:1c5c57c3b4eb9285c41cbc37e9d68bfaf1c2a91eacc40013a1071e778e8ad08d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53253400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c145f87714d4dd0bd519ebbb7a8677afff21a211117698844794ad2607dcdf1`

```dockerfile
```

-	Layers:
	-	`sha256:6b80953999027738aecb7d01480ddb49d738f353d74ce47aa691f3b73c96d860`  
		Last Modified: Wed, 16 Dec 2026 05:06:53 GMT  
		Size: 53.2 MB (53226147 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b21e4c4da5eaf8869f4e2494ee416a8dbb0f3a52073fe987f9b767f57e5f84c4`  
		Last Modified: Wed, 16 Dec 2026 05:06:49 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20`

```console
$ docker pull odoo@sha256:6db78f0b6876775dca62bd693b847e589b0c6b9c49ff5dea3a805c0f614d0655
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
$ docker pull odoo@sha256:8721a0f80f7f0142a9bda9bd7e3bac383490276c8573b30a222f2838f3ae04fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **834.1 MB (834108691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ae3c0e6454d7c4cc38a7d63817b5cf76f104374a513571647ff1cb85c7d2206`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:56:08 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 04:56:08 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 04:56:08 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 04:56:08 GMT
ARG TARGETARCH=ppc64le
# Wed, 16 Dec 2026 04:56:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 04:56:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
ENV ODOO_VERSION=20.0
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Wed, 16 Dec 2026 05:02:41 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 05:02:43 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 05:02:43 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 05:02:44 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 05:02:44 GMT
USER odoo
# Wed, 16 Dec 2026 05:02:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 05:02:44 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32fca46345f64fb312fb901060466046287d7525bd6f59c3c070b3e356e97c95`  
		Last Modified: Wed, 16 Dec 2026 05:07:00 GMT  
		Size: 249.4 MB (249376871 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b701222c6aa6e568d00634f02e403a17b0c8d9b464cea95c9a72cadf1e207319`  
		Last Modified: Wed, 16 Dec 2026 05:06:50 GMT  
		Size: 17.3 MB (17343220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:518e5cc0ce0b9f1316fa5cf2ed0fadd2a3dfc0d1d02e44380a3140bb1e1fff4b`  
		Last Modified: Wed, 16 Dec 2026 05:06:49 GMT  
		Size: 884.1 KB (884074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e877da18ff8794dfb07d9419bea8173374831718ec7c5010890faaac40fa174d`  
		Last Modified: Wed, 16 Dec 2026 05:07:39 GMT  
		Size: 532.1 MB (532090989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ecfc425cc76f0664b425d262532b0a5f9aa10dd4ed0f5eb3f9ddb5f6d9ace72`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4883dee59caebe0200f96d8f686d167dbd79b206e12335ac9d32224eb87e03f2`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46563dff4e7ff7b0360cd36b64332098ac0cf62f590abde61ab08ce54d1a0714`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bb578b5db570cc96b86c7043ea4ccd4f5ec995aec2ef48ef7cc7cceb13fd4f6`  
		Last Modified: Wed, 16 Dec 2026 05:07:29 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:c219f697d18db52aa5bd7e41af6ea63a278a4f89e3bf209634b166560936989a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56638695 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f24f5762c1385acd8f2a4da57b0769d0a756486db5e2e01b073655e3159844b1`

```dockerfile
```

-	Layers:
	-	`sha256:60cb9177482956189f9c60edc541a0773f092b5fd799ee54f3f1df4b5c87e816`  
		Last Modified: Wed, 16 Dec 2026 05:07:31 GMT  
		Size: 56.6 MB (56611142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c2e4e859f7dfc438f08d7cf1fdaf2f6773c9620f0a47de654b61320501053f64`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20.0`

```console
$ docker pull odoo@sha256:6db78f0b6876775dca62bd693b847e589b0c6b9c49ff5dea3a805c0f614d0655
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
$ docker pull odoo@sha256:8721a0f80f7f0142a9bda9bd7e3bac383490276c8573b30a222f2838f3ae04fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **834.1 MB (834108691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ae3c0e6454d7c4cc38a7d63817b5cf76f104374a513571647ff1cb85c7d2206`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:56:08 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 04:56:08 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 04:56:08 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 04:56:08 GMT
ARG TARGETARCH=ppc64le
# Wed, 16 Dec 2026 04:56:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 04:56:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
ENV ODOO_VERSION=20.0
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Wed, 16 Dec 2026 05:02:41 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 05:02:43 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 05:02:43 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 05:02:44 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 05:02:44 GMT
USER odoo
# Wed, 16 Dec 2026 05:02:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 05:02:44 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32fca46345f64fb312fb901060466046287d7525bd6f59c3c070b3e356e97c95`  
		Last Modified: Wed, 16 Dec 2026 05:07:00 GMT  
		Size: 249.4 MB (249376871 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b701222c6aa6e568d00634f02e403a17b0c8d9b464cea95c9a72cadf1e207319`  
		Last Modified: Wed, 16 Dec 2026 05:06:50 GMT  
		Size: 17.3 MB (17343220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:518e5cc0ce0b9f1316fa5cf2ed0fadd2a3dfc0d1d02e44380a3140bb1e1fff4b`  
		Last Modified: Wed, 16 Dec 2026 05:06:49 GMT  
		Size: 884.1 KB (884074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e877da18ff8794dfb07d9419bea8173374831718ec7c5010890faaac40fa174d`  
		Last Modified: Wed, 16 Dec 2026 05:07:39 GMT  
		Size: 532.1 MB (532090989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ecfc425cc76f0664b425d262532b0a5f9aa10dd4ed0f5eb3f9ddb5f6d9ace72`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4883dee59caebe0200f96d8f686d167dbd79b206e12335ac9d32224eb87e03f2`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46563dff4e7ff7b0360cd36b64332098ac0cf62f590abde61ab08ce54d1a0714`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bb578b5db570cc96b86c7043ea4ccd4f5ec995aec2ef48ef7cc7cceb13fd4f6`  
		Last Modified: Wed, 16 Dec 2026 05:07:29 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:c219f697d18db52aa5bd7e41af6ea63a278a4f89e3bf209634b166560936989a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56638695 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f24f5762c1385acd8f2a4da57b0769d0a756486db5e2e01b073655e3159844b1`

```dockerfile
```

-	Layers:
	-	`sha256:60cb9177482956189f9c60edc541a0773f092b5fd799ee54f3f1df4b5c87e816`  
		Last Modified: Wed, 16 Dec 2026 05:07:31 GMT  
		Size: 56.6 MB (56611142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c2e4e859f7dfc438f08d7cf1fdaf2f6773c9620f0a47de654b61320501053f64`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20.0-20261215`

```console
$ docker pull odoo@sha256:6db78f0b6876775dca62bd693b847e589b0c6b9c49ff5dea3a805c0f614d0655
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
$ docker pull odoo@sha256:8721a0f80f7f0142a9bda9bd7e3bac383490276c8573b30a222f2838f3ae04fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **834.1 MB (834108691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ae3c0e6454d7c4cc38a7d63817b5cf76f104374a513571647ff1cb85c7d2206`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:56:08 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 04:56:08 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 04:56:08 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 04:56:08 GMT
ARG TARGETARCH=ppc64le
# Wed, 16 Dec 2026 04:56:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 04:56:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
ENV ODOO_VERSION=20.0
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Wed, 16 Dec 2026 05:02:41 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 05:02:43 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 05:02:43 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 05:02:44 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 05:02:44 GMT
USER odoo
# Wed, 16 Dec 2026 05:02:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 05:02:44 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32fca46345f64fb312fb901060466046287d7525bd6f59c3c070b3e356e97c95`  
		Last Modified: Wed, 16 Dec 2026 05:07:00 GMT  
		Size: 249.4 MB (249376871 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b701222c6aa6e568d00634f02e403a17b0c8d9b464cea95c9a72cadf1e207319`  
		Last Modified: Wed, 16 Dec 2026 05:06:50 GMT  
		Size: 17.3 MB (17343220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:518e5cc0ce0b9f1316fa5cf2ed0fadd2a3dfc0d1d02e44380a3140bb1e1fff4b`  
		Last Modified: Wed, 16 Dec 2026 05:06:49 GMT  
		Size: 884.1 KB (884074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e877da18ff8794dfb07d9419bea8173374831718ec7c5010890faaac40fa174d`  
		Last Modified: Wed, 16 Dec 2026 05:07:39 GMT  
		Size: 532.1 MB (532090989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ecfc425cc76f0664b425d262532b0a5f9aa10dd4ed0f5eb3f9ddb5f6d9ace72`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4883dee59caebe0200f96d8f686d167dbd79b206e12335ac9d32224eb87e03f2`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46563dff4e7ff7b0360cd36b64332098ac0cf62f590abde61ab08ce54d1a0714`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bb578b5db570cc96b86c7043ea4ccd4f5ec995aec2ef48ef7cc7cceb13fd4f6`  
		Last Modified: Wed, 16 Dec 2026 05:07:29 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0-20261215` - unknown; unknown

```console
$ docker pull odoo@sha256:c219f697d18db52aa5bd7e41af6ea63a278a4f89e3bf209634b166560936989a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56638695 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f24f5762c1385acd8f2a4da57b0769d0a756486db5e2e01b073655e3159844b1`

```dockerfile
```

-	Layers:
	-	`sha256:60cb9177482956189f9c60edc541a0773f092b5fd799ee54f3f1df4b5c87e816`  
		Last Modified: Wed, 16 Dec 2026 05:07:31 GMT  
		Size: 56.6 MB (56611142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c2e4e859f7dfc438f08d7cf1fdaf2f6773c9620f0a47de654b61320501053f64`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:latest`

```console
$ docker pull odoo@sha256:6db78f0b6876775dca62bd693b847e589b0c6b9c49ff5dea3a805c0f614d0655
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
$ docker pull odoo@sha256:8721a0f80f7f0142a9bda9bd7e3bac383490276c8573b30a222f2838f3ae04fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **834.1 MB (834108691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ae3c0e6454d7c4cc38a7d63817b5cf76f104374a513571647ff1cb85c7d2206`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:56:08 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 04:56:08 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 04:56:08 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 04:56:08 GMT
ARG TARGETARCH=ppc64le
# Wed, 16 Dec 2026 04:56:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 04:56:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:59:47 GMT
ENV ODOO_VERSION=20.0
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 04:59:47 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Wed, 16 Dec 2026 05:02:41 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 05:02:43 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 05:02:43 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 05:02:43 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 05:02:44 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 05:02:44 GMT
USER odoo
# Wed, 16 Dec 2026 05:02:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 05:02:44 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32fca46345f64fb312fb901060466046287d7525bd6f59c3c070b3e356e97c95`  
		Last Modified: Wed, 16 Dec 2026 05:07:00 GMT  
		Size: 249.4 MB (249376871 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b701222c6aa6e568d00634f02e403a17b0c8d9b464cea95c9a72cadf1e207319`  
		Last Modified: Wed, 16 Dec 2026 05:06:50 GMT  
		Size: 17.3 MB (17343220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:518e5cc0ce0b9f1316fa5cf2ed0fadd2a3dfc0d1d02e44380a3140bb1e1fff4b`  
		Last Modified: Wed, 16 Dec 2026 05:06:49 GMT  
		Size: 884.1 KB (884074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e877da18ff8794dfb07d9419bea8173374831718ec7c5010890faaac40fa174d`  
		Last Modified: Wed, 16 Dec 2026 05:07:39 GMT  
		Size: 532.1 MB (532090989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ecfc425cc76f0664b425d262532b0a5f9aa10dd4ed0f5eb3f9ddb5f6d9ace72`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4883dee59caebe0200f96d8f686d167dbd79b206e12335ac9d32224eb87e03f2`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46563dff4e7ff7b0360cd36b64332098ac0cf62f590abde61ab08ce54d1a0714`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bb578b5db570cc96b86c7043ea4ccd4f5ec995aec2ef48ef7cc7cceb13fd4f6`  
		Last Modified: Wed, 16 Dec 2026 05:07:29 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:c219f697d18db52aa5bd7e41af6ea63a278a4f89e3bf209634b166560936989a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56638695 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f24f5762c1385acd8f2a4da57b0769d0a756486db5e2e01b073655e3159844b1`

```dockerfile
```

-	Layers:
	-	`sha256:60cb9177482956189f9c60edc541a0773f092b5fd799ee54f3f1df4b5c87e816`  
		Last Modified: Wed, 16 Dec 2026 05:07:31 GMT  
		Size: 56.6 MB (56611142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c2e4e859f7dfc438f08d7cf1fdaf2f6773c9620f0a47de654b61320501053f64`  
		Last Modified: Wed, 16 Dec 2026 05:07:28 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json
