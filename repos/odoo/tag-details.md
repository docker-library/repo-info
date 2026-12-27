<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `odoo`

-	[`odoo:18`](#odoo18)
-	[`odoo:18.0`](#odoo180)
-	[`odoo:18.0-20261223`](#odoo180-20261223)
-	[`odoo:19`](#odoo19)
-	[`odoo:19.0`](#odoo190)
-	[`odoo:19.0-20261223`](#odoo190-20261223)
-	[`odoo:20`](#odoo20)
-	[`odoo:20.0`](#odoo200)
-	[`odoo:20.0-20261223`](#odoo200-20261223)
-	[`odoo:latest`](#odoolatest)

## `odoo:18`

```console
$ docker pull odoo@sha256:ab5b3f619bb465b4474277ceb0f66e24a4b2c367e9c23e63a738eac49a76e8f4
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
$ docker pull odoo@sha256:c2140ee745b4f9dec6ca0e3aab146c3bfc0c9f20e2650bb4768344d439fbeb5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **679.2 MB (679237574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e382e0278e0441e36dc3a9b97beaf68c225a337f899bb97b631111779399f351`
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
# Sat, 26 Dec 2026 22:57:37 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:57:37 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:57:37 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:57:37 GMT
ARG TARGETARCH=amd64
# Sat, 26 Dec 2026 22:57:37 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:57:50 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:54 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:54 GMT
ENV ODOO_VERSION=18.0
# Sat, 26 Dec 2026 23:00:54 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:00:54 GMT
ARG ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
# Sat, 26 Dec 2026 23:02:10 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:02:10 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:02:10 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:02:10 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
USER odoo
# Sat, 26 Dec 2026 23:02:10 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:02:10 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f8ece63f2de9681578c48ec303d1d07aae7bc8f81d47475bed6e2e6cb58d288`  
		Last Modified: Sat, 26 Dec 2026 23:03:42 GMT  
		Size: 238.8 MB (238758846 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6daff202b6aa9e62a2a8e764f40bb863e77fd179c196700b43ddf6d3e4fd947`  
		Last Modified: Sat, 26 Dec 2026 23:03:34 GMT  
		Size: 16.7 MB (16675150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15dbce269956580c661f317b31de607096780e695f56ca26b62b02954ffc1e51`  
		Last Modified: Sat, 26 Dec 2026 23:03:33 GMT  
		Size: 886.1 KB (886124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e8591b3fe1965440d45d76179ddc493e76ef9c463b701fda5c2c71e25038cc7`  
		Last Modified: Sat, 26 Dec 2026 23:03:44 GMT  
		Size: 393.1 MB (393118832 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:979ff04847f25d8266fc10eae5799a50fd0fcbe53ce337a4bfcf10bcfc6a7026`  
		Last Modified: Sat, 26 Dec 2026 23:03:34 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a822996c28f5ceecfaa2b1a886823f8b3794684c1586ce1205926c0045f8f435`  
		Last Modified: Sat, 26 Dec 2026 23:03:35 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30838bb5827dbf8e53a9f846139a363170f9ecdefacca5bed3a920a6ba886300`  
		Last Modified: Sat, 26 Dec 2026 23:03:36 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6001eed680c92775c27ad2bc50bc9ed58b9775713ab0c2e98519e127a583cbc`  
		Last Modified: Sat, 26 Dec 2026 23:03:37 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:9b5abfd112e60ea4289d396c1d7380e4d1c3bd992ecd9de1ce362eca0abb2bcd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44204631 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:018bea7f3b3718b878cbf990eabd3e4ebe16452c593f2690cb89f0ec7cb18ede`

```dockerfile
```

-	Layers:
	-	`sha256:9f6327750a59540c6320436e6aadda8ea0976a660c5243010ed7d9444340594c`  
		Last Modified: Sat, 26 Dec 2026 23:03:35 GMT  
		Size: 44.2 MB (44177434 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0e264d939334790f22d443565ad2df4249fe0259640e086cd584bb598e8bfa60`  
		Last Modified: Sat, 26 Dec 2026 23:03:33 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:2af026eb2fbf19a8932512ee9dc2b1c12d94b39d20c0c75eadba4acbf773bcf5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **675.7 MB (675675626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae54a61540ae1879627dd5b829995b41683d5b778fa6633f361a1d0cd5765fa3`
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
# Sat, 26 Dec 2026 22:59:31 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:59:31 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:59:31 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:59:31 GMT
ARG TARGETARCH=arm64
# Sat, 26 Dec 2026 22:59:31 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:59:38 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:22 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:22 GMT
ENV ODOO_VERSION=18.0
# Sat, 26 Dec 2026 23:02:22 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:02:22 GMT
ARG ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
# Sat, 26 Dec 2026 23:03:47 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:03:47 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:03:47 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:03:48 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:03:48 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:03:48 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:03:48 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:03:48 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:03:48 GMT
USER odoo
# Sat, 26 Dec 2026 23:03:48 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:03:48 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac25baf96bee804a69ad44570a24c11ed50d4a50219fce56cce90202330770bf`  
		Last Modified: Sat, 26 Dec 2026 23:05:19 GMT  
		Size: 236.2 MB (236227109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61fe720e2dd4fc2efa3ec6d8bf374128b494f989edeea2eaa0df8a09a41b8267`  
		Last Modified: Sat, 26 Dec 2026 23:05:10 GMT  
		Size: 16.6 MB (16620166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff6219035249e66cbdb42a65b9495999be1a2402b176251027d1bb06aee1821c`  
		Last Modified: Sat, 26 Dec 2026 23:05:09 GMT  
		Size: 886.2 KB (886185 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a83c58e3d527f0e0e950262069d17c68ef64af27d22d39c2fd10aa7ed46b1c44`  
		Last Modified: Sat, 26 Dec 2026 23:05:22 GMT  
		Size: 393.0 MB (392971654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30d5097d9678d4100999dcce115e6a756f935d3e106ac8f991da1bd07ba78bbd`  
		Last Modified: Sat, 26 Dec 2026 23:05:11 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8910e9f6add4fb581e52363bcd58203486b447dbf39aa97112609af4a86f5602`  
		Last Modified: Sat, 26 Dec 2026 23:05:12 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8636c9a32c56c7d4e854b31b2630fbbf98253b88d36943aab39165d63091e96c`  
		Last Modified: Sat, 26 Dec 2026 23:05:12 GMT  
		Size: 599.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d2970ee8fbcb714dbfae49da824de4882cb29e974c80cff34b3b8ba00408b88`  
		Last Modified: Sat, 26 Dec 2026 23:05:13 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:0df22795603b103f2b27bf3c0668a8f6a07353e2462271d114237eba70a0a207
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44212055 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2590a2b37fe59638cc446bebcd58248248b963ecf08c590e38d33f1cf82129ae`

```dockerfile
```

-	Layers:
	-	`sha256:4841dec7af3d8d0eb4ae07dd1857bb81542279f02285a58f88f2161c96709888`  
		Last Modified: Sat, 26 Dec 2026 23:05:12 GMT  
		Size: 44.2 MB (44184706 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2356e70a8095bc93413c256e690b1babc387d74aa0249fbf1946f888323061b4`  
		Last Modified: Sat, 26 Dec 2026 23:05:09 GMT  
		Size: 27.3 KB (27349 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18` - linux; ppc64le

```console
$ docker pull odoo@sha256:b4c1088d50c2adf48418ef4dd2dcbe9705606b8d1e00273e5460939d866f4eec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.8 MB (695819128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6245211036df082570599e06b4460771f16bbe1d05c1e5fc2163234a715aa251`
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
# Sat, 26 Dec 2026 23:18:13 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 23:18:13 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 23:18:13 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 23:18:13 GMT
ARG TARGETARCH=ppc64le
# Sat, 26 Dec 2026 23:18:13 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 23:18:40 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
ENV ODOO_VERSION=18.0
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
# Sat, 26 Dec 2026 23:32:22 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:32:23 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:32:24 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:32:24 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:32:24 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:32:24 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:32:24 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:32:24 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:32:24 GMT
USER odoo
# Sat, 26 Dec 2026 23:32:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:32:24 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3ecf7870cc26ff03fb769d62cbc7e52ed902e66013b388711b33d6cd5bd6ea`  
		Last Modified: Sat, 26 Dec 2026 23:30:18 GMT  
		Size: 249.4 MB (249407293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:452572316bb2cb2ee5e9a32f890595a6032198a0adef177df2c6a0a590e9437c`  
		Last Modified: Sat, 26 Dec 2026 23:30:09 GMT  
		Size: 17.3 MB (17345440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc081c6dbc95480dcf8831b5ddda92dc65c46d4963c5223d176c815363d97778`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 887.1 KB (887084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56fcba948993f339940edb39fcaa88e07142be3d7b5f7b639c8869362763b240`  
		Last Modified: Sat, 26 Dec 2026 23:35:38 GMT  
		Size: 393.8 MB (393765741 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d254a0407f46f383a29ca7a34cb6e8b94fea58272124eeede98f107fd0394bff`  
		Last Modified: Sat, 26 Dec 2026 23:35:30 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75931cda5b2ff246683080f981fae149ae0a099f0b3e2beea0f86854cef92aa2`  
		Last Modified: Sat, 26 Dec 2026 23:35:29 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96f6134ebf4cdf97588da0c98b8898067ab8e2fc36124c02526f6fbd488af633`  
		Last Modified: Sat, 26 Dec 2026 23:35:30 GMT  
		Size: 599.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cf704caa593efb194350bdf76966a5d6ab15ab3f63395317211a73214284b13`  
		Last Modified: Sat, 26 Dec 2026 23:35:31 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:76b2125d8c469691903db6d0ccdf90b64ac14054438015443cd61e9cc868bb5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44213051 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f7db7d3275344a4a5d63683bf18aa9e8dfd7e2bbf1f7f44c46139a83071397b`

```dockerfile
```

-	Layers:
	-	`sha256:fa623b94838cda71b4b052d170c45ea426d477e006ebf8e26d49b482d72f6c57`  
		Last Modified: Sat, 26 Dec 2026 23:35:32 GMT  
		Size: 44.2 MB (44185798 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:766df2ee3b24266f1439f24b062782bec6109c042312f63beab1f2bc0dba5f2a`  
		Last Modified: Sat, 26 Dec 2026 23:35:30 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:18.0`

```console
$ docker pull odoo@sha256:ab5b3f619bb465b4474277ceb0f66e24a4b2c367e9c23e63a738eac49a76e8f4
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
$ docker pull odoo@sha256:c2140ee745b4f9dec6ca0e3aab146c3bfc0c9f20e2650bb4768344d439fbeb5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **679.2 MB (679237574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e382e0278e0441e36dc3a9b97beaf68c225a337f899bb97b631111779399f351`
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
# Sat, 26 Dec 2026 22:57:37 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:57:37 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:57:37 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:57:37 GMT
ARG TARGETARCH=amd64
# Sat, 26 Dec 2026 22:57:37 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:57:50 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:54 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:54 GMT
ENV ODOO_VERSION=18.0
# Sat, 26 Dec 2026 23:00:54 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:00:54 GMT
ARG ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
# Sat, 26 Dec 2026 23:02:10 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:02:10 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:02:10 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:02:10 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
USER odoo
# Sat, 26 Dec 2026 23:02:10 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:02:10 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f8ece63f2de9681578c48ec303d1d07aae7bc8f81d47475bed6e2e6cb58d288`  
		Last Modified: Sat, 26 Dec 2026 23:03:42 GMT  
		Size: 238.8 MB (238758846 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6daff202b6aa9e62a2a8e764f40bb863e77fd179c196700b43ddf6d3e4fd947`  
		Last Modified: Sat, 26 Dec 2026 23:03:34 GMT  
		Size: 16.7 MB (16675150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15dbce269956580c661f317b31de607096780e695f56ca26b62b02954ffc1e51`  
		Last Modified: Sat, 26 Dec 2026 23:03:33 GMT  
		Size: 886.1 KB (886124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e8591b3fe1965440d45d76179ddc493e76ef9c463b701fda5c2c71e25038cc7`  
		Last Modified: Sat, 26 Dec 2026 23:03:44 GMT  
		Size: 393.1 MB (393118832 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:979ff04847f25d8266fc10eae5799a50fd0fcbe53ce337a4bfcf10bcfc6a7026`  
		Last Modified: Sat, 26 Dec 2026 23:03:34 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a822996c28f5ceecfaa2b1a886823f8b3794684c1586ce1205926c0045f8f435`  
		Last Modified: Sat, 26 Dec 2026 23:03:35 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30838bb5827dbf8e53a9f846139a363170f9ecdefacca5bed3a920a6ba886300`  
		Last Modified: Sat, 26 Dec 2026 23:03:36 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6001eed680c92775c27ad2bc50bc9ed58b9775713ab0c2e98519e127a583cbc`  
		Last Modified: Sat, 26 Dec 2026 23:03:37 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:9b5abfd112e60ea4289d396c1d7380e4d1c3bd992ecd9de1ce362eca0abb2bcd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44204631 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:018bea7f3b3718b878cbf990eabd3e4ebe16452c593f2690cb89f0ec7cb18ede`

```dockerfile
```

-	Layers:
	-	`sha256:9f6327750a59540c6320436e6aadda8ea0976a660c5243010ed7d9444340594c`  
		Last Modified: Sat, 26 Dec 2026 23:03:35 GMT  
		Size: 44.2 MB (44177434 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0e264d939334790f22d443565ad2df4249fe0259640e086cd584bb598e8bfa60`  
		Last Modified: Sat, 26 Dec 2026 23:03:33 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:2af026eb2fbf19a8932512ee9dc2b1c12d94b39d20c0c75eadba4acbf773bcf5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **675.7 MB (675675626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae54a61540ae1879627dd5b829995b41683d5b778fa6633f361a1d0cd5765fa3`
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
# Sat, 26 Dec 2026 22:59:31 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:59:31 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:59:31 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:59:31 GMT
ARG TARGETARCH=arm64
# Sat, 26 Dec 2026 22:59:31 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:59:38 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:22 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:22 GMT
ENV ODOO_VERSION=18.0
# Sat, 26 Dec 2026 23:02:22 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:02:22 GMT
ARG ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
# Sat, 26 Dec 2026 23:03:47 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:03:47 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:03:47 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:03:48 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:03:48 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:03:48 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:03:48 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:03:48 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:03:48 GMT
USER odoo
# Sat, 26 Dec 2026 23:03:48 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:03:48 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac25baf96bee804a69ad44570a24c11ed50d4a50219fce56cce90202330770bf`  
		Last Modified: Sat, 26 Dec 2026 23:05:19 GMT  
		Size: 236.2 MB (236227109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61fe720e2dd4fc2efa3ec6d8bf374128b494f989edeea2eaa0df8a09a41b8267`  
		Last Modified: Sat, 26 Dec 2026 23:05:10 GMT  
		Size: 16.6 MB (16620166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff6219035249e66cbdb42a65b9495999be1a2402b176251027d1bb06aee1821c`  
		Last Modified: Sat, 26 Dec 2026 23:05:09 GMT  
		Size: 886.2 KB (886185 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a83c58e3d527f0e0e950262069d17c68ef64af27d22d39c2fd10aa7ed46b1c44`  
		Last Modified: Sat, 26 Dec 2026 23:05:22 GMT  
		Size: 393.0 MB (392971654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30d5097d9678d4100999dcce115e6a756f935d3e106ac8f991da1bd07ba78bbd`  
		Last Modified: Sat, 26 Dec 2026 23:05:11 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8910e9f6add4fb581e52363bcd58203486b447dbf39aa97112609af4a86f5602`  
		Last Modified: Sat, 26 Dec 2026 23:05:12 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8636c9a32c56c7d4e854b31b2630fbbf98253b88d36943aab39165d63091e96c`  
		Last Modified: Sat, 26 Dec 2026 23:05:12 GMT  
		Size: 599.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d2970ee8fbcb714dbfae49da824de4882cb29e974c80cff34b3b8ba00408b88`  
		Last Modified: Sat, 26 Dec 2026 23:05:13 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:0df22795603b103f2b27bf3c0668a8f6a07353e2462271d114237eba70a0a207
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44212055 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2590a2b37fe59638cc446bebcd58248248b963ecf08c590e38d33f1cf82129ae`

```dockerfile
```

-	Layers:
	-	`sha256:4841dec7af3d8d0eb4ae07dd1857bb81542279f02285a58f88f2161c96709888`  
		Last Modified: Sat, 26 Dec 2026 23:05:12 GMT  
		Size: 44.2 MB (44184706 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2356e70a8095bc93413c256e690b1babc387d74aa0249fbf1946f888323061b4`  
		Last Modified: Sat, 26 Dec 2026 23:05:09 GMT  
		Size: 27.3 KB (27349 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0` - linux; ppc64le

```console
$ docker pull odoo@sha256:b4c1088d50c2adf48418ef4dd2dcbe9705606b8d1e00273e5460939d866f4eec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.8 MB (695819128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6245211036df082570599e06b4460771f16bbe1d05c1e5fc2163234a715aa251`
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
# Sat, 26 Dec 2026 23:18:13 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 23:18:13 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 23:18:13 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 23:18:13 GMT
ARG TARGETARCH=ppc64le
# Sat, 26 Dec 2026 23:18:13 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 23:18:40 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
ENV ODOO_VERSION=18.0
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
# Sat, 26 Dec 2026 23:32:22 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:32:23 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:32:24 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:32:24 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:32:24 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:32:24 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:32:24 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:32:24 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:32:24 GMT
USER odoo
# Sat, 26 Dec 2026 23:32:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:32:24 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3ecf7870cc26ff03fb769d62cbc7e52ed902e66013b388711b33d6cd5bd6ea`  
		Last Modified: Sat, 26 Dec 2026 23:30:18 GMT  
		Size: 249.4 MB (249407293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:452572316bb2cb2ee5e9a32f890595a6032198a0adef177df2c6a0a590e9437c`  
		Last Modified: Sat, 26 Dec 2026 23:30:09 GMT  
		Size: 17.3 MB (17345440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc081c6dbc95480dcf8831b5ddda92dc65c46d4963c5223d176c815363d97778`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 887.1 KB (887084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56fcba948993f339940edb39fcaa88e07142be3d7b5f7b639c8869362763b240`  
		Last Modified: Sat, 26 Dec 2026 23:35:38 GMT  
		Size: 393.8 MB (393765741 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d254a0407f46f383a29ca7a34cb6e8b94fea58272124eeede98f107fd0394bff`  
		Last Modified: Sat, 26 Dec 2026 23:35:30 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75931cda5b2ff246683080f981fae149ae0a099f0b3e2beea0f86854cef92aa2`  
		Last Modified: Sat, 26 Dec 2026 23:35:29 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96f6134ebf4cdf97588da0c98b8898067ab8e2fc36124c02526f6fbd488af633`  
		Last Modified: Sat, 26 Dec 2026 23:35:30 GMT  
		Size: 599.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cf704caa593efb194350bdf76966a5d6ab15ab3f63395317211a73214284b13`  
		Last Modified: Sat, 26 Dec 2026 23:35:31 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:76b2125d8c469691903db6d0ccdf90b64ac14054438015443cd61e9cc868bb5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44213051 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f7db7d3275344a4a5d63683bf18aa9e8dfd7e2bbf1f7f44c46139a83071397b`

```dockerfile
```

-	Layers:
	-	`sha256:fa623b94838cda71b4b052d170c45ea426d477e006ebf8e26d49b482d72f6c57`  
		Last Modified: Sat, 26 Dec 2026 23:35:32 GMT  
		Size: 44.2 MB (44185798 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:766df2ee3b24266f1439f24b062782bec6109c042312f63beab1f2bc0dba5f2a`  
		Last Modified: Sat, 26 Dec 2026 23:35:30 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:18.0-20261223`

```console
$ docker pull odoo@sha256:ab5b3f619bb465b4474277ceb0f66e24a4b2c367e9c23e63a738eac49a76e8f4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:18.0-20261223` - linux; amd64

```console
$ docker pull odoo@sha256:c2140ee745b4f9dec6ca0e3aab146c3bfc0c9f20e2650bb4768344d439fbeb5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **679.2 MB (679237574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e382e0278e0441e36dc3a9b97beaf68c225a337f899bb97b631111779399f351`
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
# Sat, 26 Dec 2026 22:57:37 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:57:37 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:57:37 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:57:37 GMT
ARG TARGETARCH=amd64
# Sat, 26 Dec 2026 22:57:37 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:57:50 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:54 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:54 GMT
ENV ODOO_VERSION=18.0
# Sat, 26 Dec 2026 23:00:54 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:00:54 GMT
ARG ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
# Sat, 26 Dec 2026 23:02:10 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:02:10 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:02:10 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:02:10 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:02:10 GMT
USER odoo
# Sat, 26 Dec 2026 23:02:10 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:02:10 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f8ece63f2de9681578c48ec303d1d07aae7bc8f81d47475bed6e2e6cb58d288`  
		Last Modified: Sat, 26 Dec 2026 23:03:42 GMT  
		Size: 238.8 MB (238758846 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6daff202b6aa9e62a2a8e764f40bb863e77fd179c196700b43ddf6d3e4fd947`  
		Last Modified: Sat, 26 Dec 2026 23:03:34 GMT  
		Size: 16.7 MB (16675150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15dbce269956580c661f317b31de607096780e695f56ca26b62b02954ffc1e51`  
		Last Modified: Sat, 26 Dec 2026 23:03:33 GMT  
		Size: 886.1 KB (886124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e8591b3fe1965440d45d76179ddc493e76ef9c463b701fda5c2c71e25038cc7`  
		Last Modified: Sat, 26 Dec 2026 23:03:44 GMT  
		Size: 393.1 MB (393118832 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:979ff04847f25d8266fc10eae5799a50fd0fcbe53ce337a4bfcf10bcfc6a7026`  
		Last Modified: Sat, 26 Dec 2026 23:03:34 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a822996c28f5ceecfaa2b1a886823f8b3794684c1586ce1205926c0045f8f435`  
		Last Modified: Sat, 26 Dec 2026 23:03:35 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30838bb5827dbf8e53a9f846139a363170f9ecdefacca5bed3a920a6ba886300`  
		Last Modified: Sat, 26 Dec 2026 23:03:36 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6001eed680c92775c27ad2bc50bc9ed58b9775713ab0c2e98519e127a583cbc`  
		Last Modified: Sat, 26 Dec 2026 23:03:37 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0-20261223` - unknown; unknown

```console
$ docker pull odoo@sha256:9b5abfd112e60ea4289d396c1d7380e4d1c3bd992ecd9de1ce362eca0abb2bcd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44204631 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:018bea7f3b3718b878cbf990eabd3e4ebe16452c593f2690cb89f0ec7cb18ede`

```dockerfile
```

-	Layers:
	-	`sha256:9f6327750a59540c6320436e6aadda8ea0976a660c5243010ed7d9444340594c`  
		Last Modified: Sat, 26 Dec 2026 23:03:35 GMT  
		Size: 44.2 MB (44177434 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0e264d939334790f22d443565ad2df4249fe0259640e086cd584bb598e8bfa60`  
		Last Modified: Sat, 26 Dec 2026 23:03:33 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0-20261223` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:2af026eb2fbf19a8932512ee9dc2b1c12d94b39d20c0c75eadba4acbf773bcf5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **675.7 MB (675675626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae54a61540ae1879627dd5b829995b41683d5b778fa6633f361a1d0cd5765fa3`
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
# Sat, 26 Dec 2026 22:59:31 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:59:31 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:59:31 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:59:31 GMT
ARG TARGETARCH=arm64
# Sat, 26 Dec 2026 22:59:31 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:59:38 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:22 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:22 GMT
ENV ODOO_VERSION=18.0
# Sat, 26 Dec 2026 23:02:22 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:02:22 GMT
ARG ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
# Sat, 26 Dec 2026 23:03:47 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:03:47 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:03:47 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:03:48 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:03:48 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:03:48 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:03:48 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:03:48 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:03:48 GMT
USER odoo
# Sat, 26 Dec 2026 23:03:48 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:03:48 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac25baf96bee804a69ad44570a24c11ed50d4a50219fce56cce90202330770bf`  
		Last Modified: Sat, 26 Dec 2026 23:05:19 GMT  
		Size: 236.2 MB (236227109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61fe720e2dd4fc2efa3ec6d8bf374128b494f989edeea2eaa0df8a09a41b8267`  
		Last Modified: Sat, 26 Dec 2026 23:05:10 GMT  
		Size: 16.6 MB (16620166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff6219035249e66cbdb42a65b9495999be1a2402b176251027d1bb06aee1821c`  
		Last Modified: Sat, 26 Dec 2026 23:05:09 GMT  
		Size: 886.2 KB (886185 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a83c58e3d527f0e0e950262069d17c68ef64af27d22d39c2fd10aa7ed46b1c44`  
		Last Modified: Sat, 26 Dec 2026 23:05:22 GMT  
		Size: 393.0 MB (392971654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30d5097d9678d4100999dcce115e6a756f935d3e106ac8f991da1bd07ba78bbd`  
		Last Modified: Sat, 26 Dec 2026 23:05:11 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8910e9f6add4fb581e52363bcd58203486b447dbf39aa97112609af4a86f5602`  
		Last Modified: Sat, 26 Dec 2026 23:05:12 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8636c9a32c56c7d4e854b31b2630fbbf98253b88d36943aab39165d63091e96c`  
		Last Modified: Sat, 26 Dec 2026 23:05:12 GMT  
		Size: 599.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d2970ee8fbcb714dbfae49da824de4882cb29e974c80cff34b3b8ba00408b88`  
		Last Modified: Sat, 26 Dec 2026 23:05:13 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0-20261223` - unknown; unknown

```console
$ docker pull odoo@sha256:0df22795603b103f2b27bf3c0668a8f6a07353e2462271d114237eba70a0a207
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44212055 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2590a2b37fe59638cc446bebcd58248248b963ecf08c590e38d33f1cf82129ae`

```dockerfile
```

-	Layers:
	-	`sha256:4841dec7af3d8d0eb4ae07dd1857bb81542279f02285a58f88f2161c96709888`  
		Last Modified: Sat, 26 Dec 2026 23:05:12 GMT  
		Size: 44.2 MB (44184706 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2356e70a8095bc93413c256e690b1babc387d74aa0249fbf1946f888323061b4`  
		Last Modified: Sat, 26 Dec 2026 23:05:09 GMT  
		Size: 27.3 KB (27349 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0-20261223` - linux; ppc64le

```console
$ docker pull odoo@sha256:b4c1088d50c2adf48418ef4dd2dcbe9705606b8d1e00273e5460939d866f4eec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.8 MB (695819128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6245211036df082570599e06b4460771f16bbe1d05c1e5fc2163234a715aa251`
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
# Sat, 26 Dec 2026 23:18:13 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 23:18:13 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 23:18:13 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 23:18:13 GMT
ARG TARGETARCH=ppc64le
# Sat, 26 Dec 2026 23:18:13 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 23:18:40 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
ENV ODOO_VERSION=18.0
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
# Sat, 26 Dec 2026 23:32:22 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:32:23 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:32:24 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:32:24 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=a12db78e73f7877c24e9a76c781300958fdff621
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:32:24 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:32:24 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:32:24 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:32:24 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:32:24 GMT
USER odoo
# Sat, 26 Dec 2026 23:32:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:32:24 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3ecf7870cc26ff03fb769d62cbc7e52ed902e66013b388711b33d6cd5bd6ea`  
		Last Modified: Sat, 26 Dec 2026 23:30:18 GMT  
		Size: 249.4 MB (249407293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:452572316bb2cb2ee5e9a32f890595a6032198a0adef177df2c6a0a590e9437c`  
		Last Modified: Sat, 26 Dec 2026 23:30:09 GMT  
		Size: 17.3 MB (17345440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc081c6dbc95480dcf8831b5ddda92dc65c46d4963c5223d176c815363d97778`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 887.1 KB (887084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56fcba948993f339940edb39fcaa88e07142be3d7b5f7b639c8869362763b240`  
		Last Modified: Sat, 26 Dec 2026 23:35:38 GMT  
		Size: 393.8 MB (393765741 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d254a0407f46f383a29ca7a34cb6e8b94fea58272124eeede98f107fd0394bff`  
		Last Modified: Sat, 26 Dec 2026 23:35:30 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75931cda5b2ff246683080f981fae149ae0a099f0b3e2beea0f86854cef92aa2`  
		Last Modified: Sat, 26 Dec 2026 23:35:29 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96f6134ebf4cdf97588da0c98b8898067ab8e2fc36124c02526f6fbd488af633`  
		Last Modified: Sat, 26 Dec 2026 23:35:30 GMT  
		Size: 599.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cf704caa593efb194350bdf76966a5d6ab15ab3f63395317211a73214284b13`  
		Last Modified: Sat, 26 Dec 2026 23:35:31 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0-20261223` - unknown; unknown

```console
$ docker pull odoo@sha256:76b2125d8c469691903db6d0ccdf90b64ac14054438015443cd61e9cc868bb5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44213051 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f7db7d3275344a4a5d63683bf18aa9e8dfd7e2bbf1f7f44c46139a83071397b`

```dockerfile
```

-	Layers:
	-	`sha256:fa623b94838cda71b4b052d170c45ea426d477e006ebf8e26d49b482d72f6c57`  
		Last Modified: Sat, 26 Dec 2026 23:35:32 GMT  
		Size: 44.2 MB (44185798 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:766df2ee3b24266f1439f24b062782bec6109c042312f63beab1f2bc0dba5f2a`  
		Last Modified: Sat, 26 Dec 2026 23:35:30 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19`

```console
$ docker pull odoo@sha256:ecba90513ed3f4e79e062abd52ce049391a958c2a243084ef12aec2a1d2876e2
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
$ docker pull odoo@sha256:08ac084129cd1c26b146134413815016f5f8e54a83e03a4df1f59d3c7c638e40
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **706.5 MB (706474439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9d9baef7341cee7044a28c0ee1e2f1c7a6ef65afbec82b7780def6f7b2d4cd2`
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
# Sat, 26 Dec 2026 22:57:36 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:57:36 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:57:36 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:57:36 GMT
ARG TARGETARCH=amd64
# Sat, 26 Dec 2026 22:57:36 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:57:50 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:50 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:50 GMT
ENV ODOO_VERSION=19.0
# Sat, 26 Dec 2026 23:00:50 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:00:50 GMT
ARG ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
# Sat, 26 Dec 2026 23:02:16 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:02:16 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:02:16 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:02:17 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:02:17 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:02:17 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:02:17 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:02:17 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:02:17 GMT
USER odoo
# Sat, 26 Dec 2026 23:02:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:02:17 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f3d54f6d4879b277cf17af215536211554ce2e94766b69c6b1e0d092d1420a2`  
		Last Modified: Sat, 26 Dec 2026 23:04:05 GMT  
		Size: 238.8 MB (238758861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8399f75614b2c4ada438fe9ae3d150cc5e75dc6bc61af0995bc31a812b39c034`  
		Last Modified: Sat, 26 Dec 2026 23:03:56 GMT  
		Size: 16.7 MB (16675196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d53cab4208370c6bf0bc02000f39bc9ca037a5f85a558988f3184ff168edeed`  
		Last Modified: Sat, 26 Dec 2026 23:03:55 GMT  
		Size: 886.1 KB (886113 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74eae4375ce485db9db81a8c3aad76a69d3d571014130aaf7074fc10be0ce47b`  
		Last Modified: Sat, 26 Dec 2026 23:04:08 GMT  
		Size: 420.4 MB (420355697 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9d12f6c255a45362fa4ff8dcb70d2c04a3d3591b12a3f8a9c92daadaefaf446`  
		Last Modified: Sat, 26 Dec 2026 23:03:56 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdd4a30bfddabb78c1dc6c14bd3458e25793e3809dbfbeed0d310226ef079106`  
		Last Modified: Sat, 26 Dec 2026 23:03:58 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:713183dd2c5fe352b99f762c74110dfe673c4557fed02567c1aed155e2d0b816`  
		Last Modified: Sat, 26 Dec 2026 23:03:58 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6330769134ff8bde49989de83e5c94a48fae84004f607cae462197b98943d579`  
		Last Modified: Sat, 26 Dec 2026 23:03:59 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:eceedbc573b078a0495208d927e0e45cf6e4bccf3a582773f560fe47542135eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53290495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e583b5dbde1b349fb41dae42670aaed19e9520ca2204accf434b13a34707f6bd`

```dockerfile
```

-	Layers:
	-	`sha256:c41a1dbdb5495d4708aa20fd1e13f3f6ec5aa7e27146e9996dc333a9958cbc1c`  
		Last Modified: Sat, 26 Dec 2026 23:03:58 GMT  
		Size: 53.3 MB (53263298 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:03a04917885bfb14b970ec280b020abddadbc8988e9259d0eee5ebe164f9503b`  
		Last Modified: Sat, 26 Dec 2026 23:03:55 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:a8cf0d89a85c87ae374dfba2f43f3d3c55a5937cca06125f46b000df0d97315e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **702.9 MB (702917829 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f46bd3c2d6748172919464e550504d839038760fe5eb1050c2590442e434772`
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
# Sat, 26 Dec 2026 22:59:31 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:59:31 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:59:31 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:59:31 GMT
ARG TARGETARCH=arm64
# Sat, 26 Dec 2026 22:59:31 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:59:39 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
ENV ODOO_VERSION=19.0
# Sat, 26 Dec 2026 23:02:23 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:02:23 GMT
ARG ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
# Sat, 26 Dec 2026 23:03:55 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:03:55 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:03:55 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:03:55 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
USER odoo
# Sat, 26 Dec 2026 23:03:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:03:55 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21d6feecf29ab086437234d20a681826f607211c2661d5f4ed904489c3ec3750`  
		Last Modified: Sat, 26 Dec 2026 23:05:49 GMT  
		Size: 236.2 MB (236226834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ac58040dcb4e00a7a2d8a48b55b39866622966f78161315c558a8517037258`  
		Last Modified: Sat, 26 Dec 2026 23:05:42 GMT  
		Size: 16.6 MB (16620190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1868a11688d03079d9ab444381753f5a3e617b9d55950c9782b426832051deb4`  
		Last Modified: Sat, 26 Dec 2026 23:05:40 GMT  
		Size: 886.1 KB (886057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eedca5e54c8694a604501c6ec263678adacdc493f2d2e5034a474d78ed19e1e`  
		Last Modified: Sat, 26 Dec 2026 23:05:52 GMT  
		Size: 420.2 MB (420214292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91c2c5f95eda872447b5e44b52e4336ed024eb945113db85615fe781edd7efa4`  
		Last Modified: Sat, 26 Dec 2026 23:05:42 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bbf4c4a724c31507c7e2931b0691e7d4259ee953f87247184ab605b9cbd1ced`  
		Last Modified: Sat, 26 Dec 2026 23:05:43 GMT  
		Size: 554.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3d3fe28a5ef5ba94f2b43b852c5b5f9c79cd0186288bcba3f971f02f80b920d`  
		Last Modified: Sat, 26 Dec 2026 23:05:43 GMT  
		Size: 594.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec754976fe679b165b07dcd6fa24f284f63967cc586bcd034aa4446974ca0b88`  
		Last Modified: Sat, 26 Dec 2026 23:05:44 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:94a91f772c55d2507d1e53b26cc1a3cc7ac37308770da50021b18556e3991526
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53297919 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b21a2a8e34e64d5ae617e917755a0fd38360bac58683c0f713334dcd6bdf8ccd`

```dockerfile
```

-	Layers:
	-	`sha256:3cec24ea5f3d83df731b01de9d28a0906d384ecde755d3646fbe6cfcd5705c4c`  
		Last Modified: Sat, 26 Dec 2026 23:05:44 GMT  
		Size: 53.3 MB (53270570 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6fd3f1b6976fee50634b3c6ab2bc10e817787584c334e5d039d10b81a5cde0ba`  
		Last Modified: Sat, 26 Dec 2026 23:05:40 GMT  
		Size: 27.3 KB (27349 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19` - linux; ppc64le

```console
$ docker pull odoo@sha256:44a1af71eafe5cd473d0b4c6d962bd4c69df14c13010a6aae3ce5e79d6259e76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **723.1 MB (723072740 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:056a4d4f8b0fb95a3e3a53f15768bbcbc0c334981d5414ca82ced45d960bb050`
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
# Sat, 26 Dec 2026 23:18:13 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 23:18:13 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 23:18:13 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 23:18:13 GMT
ARG TARGETARCH=ppc64le
# Sat, 26 Dec 2026 23:18:13 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 23:18:40 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
ENV ODOO_VERSION=19.0
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
# Sat, 26 Dec 2026 23:25:44 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:25:46 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:25:46 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:25:46 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
USER odoo
# Sat, 26 Dec 2026 23:25:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:25:46 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3ecf7870cc26ff03fb769d62cbc7e52ed902e66013b388711b33d6cd5bd6ea`  
		Last Modified: Sat, 26 Dec 2026 23:30:18 GMT  
		Size: 249.4 MB (249407293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:452572316bb2cb2ee5e9a32f890595a6032198a0adef177df2c6a0a590e9437c`  
		Last Modified: Sat, 26 Dec 2026 23:30:09 GMT  
		Size: 17.3 MB (17345440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc081c6dbc95480dcf8831b5ddda92dc65c46d4963c5223d176c815363d97778`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 887.1 KB (887084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:197f15e709d1aeca053ab67ed27adedac3e20104292480ca21c9f88e5fe73e45`  
		Last Modified: Sat, 26 Dec 2026 23:30:21 GMT  
		Size: 421.0 MB (421019402 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8a8322e620b89cff02d393db787e39766a9ea6b26c7a9dad9b60d3dc6ad558b`  
		Last Modified: Sat, 26 Dec 2026 23:30:09 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27426ba6f07225d19755f723f04f9eae045f851b0d2bedb2c4b0ebce9d41be6a`  
		Last Modified: Sat, 26 Dec 2026 23:30:10 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce50ceb3f42dd4ddad88864bfdaf85bc0736b0d3237bc083b5b9f11661d2fc36`  
		Last Modified: Sat, 26 Dec 2026 23:30:10 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b852a4e860f127f161692608365fa93f75bc85b804f0c50bcd00015117b86636`  
		Last Modified: Sat, 26 Dec 2026 23:30:11 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:b19b6112c36778205d1ae33e42a4f0871ca6f3aef05bb11fe16432125c4f5d24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53298915 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f4832a92fff71155495eec03cb06861f558aaaca55b9e88d687d7d17707b697`

```dockerfile
```

-	Layers:
	-	`sha256:ed9c0fd6d4fb9f382c51288d5bc29e4e268a321215139948c2c865cdea7ca92d`  
		Last Modified: Sat, 26 Dec 2026 23:30:11 GMT  
		Size: 53.3 MB (53271662 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dcb5f301adbb0af70fd9aed62f073f9621e34bef5b39382e9fdd4652b561a143`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19.0`

```console
$ docker pull odoo@sha256:ecba90513ed3f4e79e062abd52ce049391a958c2a243084ef12aec2a1d2876e2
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
$ docker pull odoo@sha256:08ac084129cd1c26b146134413815016f5f8e54a83e03a4df1f59d3c7c638e40
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **706.5 MB (706474439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9d9baef7341cee7044a28c0ee1e2f1c7a6ef65afbec82b7780def6f7b2d4cd2`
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
# Sat, 26 Dec 2026 22:57:36 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:57:36 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:57:36 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:57:36 GMT
ARG TARGETARCH=amd64
# Sat, 26 Dec 2026 22:57:36 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:57:50 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:50 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:50 GMT
ENV ODOO_VERSION=19.0
# Sat, 26 Dec 2026 23:00:50 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:00:50 GMT
ARG ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
# Sat, 26 Dec 2026 23:02:16 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:02:16 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:02:16 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:02:17 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:02:17 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:02:17 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:02:17 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:02:17 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:02:17 GMT
USER odoo
# Sat, 26 Dec 2026 23:02:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:02:17 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f3d54f6d4879b277cf17af215536211554ce2e94766b69c6b1e0d092d1420a2`  
		Last Modified: Sat, 26 Dec 2026 23:04:05 GMT  
		Size: 238.8 MB (238758861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8399f75614b2c4ada438fe9ae3d150cc5e75dc6bc61af0995bc31a812b39c034`  
		Last Modified: Sat, 26 Dec 2026 23:03:56 GMT  
		Size: 16.7 MB (16675196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d53cab4208370c6bf0bc02000f39bc9ca037a5f85a558988f3184ff168edeed`  
		Last Modified: Sat, 26 Dec 2026 23:03:55 GMT  
		Size: 886.1 KB (886113 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74eae4375ce485db9db81a8c3aad76a69d3d571014130aaf7074fc10be0ce47b`  
		Last Modified: Sat, 26 Dec 2026 23:04:08 GMT  
		Size: 420.4 MB (420355697 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9d12f6c255a45362fa4ff8dcb70d2c04a3d3591b12a3f8a9c92daadaefaf446`  
		Last Modified: Sat, 26 Dec 2026 23:03:56 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdd4a30bfddabb78c1dc6c14bd3458e25793e3809dbfbeed0d310226ef079106`  
		Last Modified: Sat, 26 Dec 2026 23:03:58 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:713183dd2c5fe352b99f762c74110dfe673c4557fed02567c1aed155e2d0b816`  
		Last Modified: Sat, 26 Dec 2026 23:03:58 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6330769134ff8bde49989de83e5c94a48fae84004f607cae462197b98943d579`  
		Last Modified: Sat, 26 Dec 2026 23:03:59 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:eceedbc573b078a0495208d927e0e45cf6e4bccf3a582773f560fe47542135eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53290495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e583b5dbde1b349fb41dae42670aaed19e9520ca2204accf434b13a34707f6bd`

```dockerfile
```

-	Layers:
	-	`sha256:c41a1dbdb5495d4708aa20fd1e13f3f6ec5aa7e27146e9996dc333a9958cbc1c`  
		Last Modified: Sat, 26 Dec 2026 23:03:58 GMT  
		Size: 53.3 MB (53263298 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:03a04917885bfb14b970ec280b020abddadbc8988e9259d0eee5ebe164f9503b`  
		Last Modified: Sat, 26 Dec 2026 23:03:55 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:a8cf0d89a85c87ae374dfba2f43f3d3c55a5937cca06125f46b000df0d97315e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **702.9 MB (702917829 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f46bd3c2d6748172919464e550504d839038760fe5eb1050c2590442e434772`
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
# Sat, 26 Dec 2026 22:59:31 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:59:31 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:59:31 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:59:31 GMT
ARG TARGETARCH=arm64
# Sat, 26 Dec 2026 22:59:31 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:59:39 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
ENV ODOO_VERSION=19.0
# Sat, 26 Dec 2026 23:02:23 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:02:23 GMT
ARG ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
# Sat, 26 Dec 2026 23:03:55 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:03:55 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:03:55 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:03:55 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
USER odoo
# Sat, 26 Dec 2026 23:03:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:03:55 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21d6feecf29ab086437234d20a681826f607211c2661d5f4ed904489c3ec3750`  
		Last Modified: Sat, 26 Dec 2026 23:05:49 GMT  
		Size: 236.2 MB (236226834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ac58040dcb4e00a7a2d8a48b55b39866622966f78161315c558a8517037258`  
		Last Modified: Sat, 26 Dec 2026 23:05:42 GMT  
		Size: 16.6 MB (16620190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1868a11688d03079d9ab444381753f5a3e617b9d55950c9782b426832051deb4`  
		Last Modified: Sat, 26 Dec 2026 23:05:40 GMT  
		Size: 886.1 KB (886057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eedca5e54c8694a604501c6ec263678adacdc493f2d2e5034a474d78ed19e1e`  
		Last Modified: Sat, 26 Dec 2026 23:05:52 GMT  
		Size: 420.2 MB (420214292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91c2c5f95eda872447b5e44b52e4336ed024eb945113db85615fe781edd7efa4`  
		Last Modified: Sat, 26 Dec 2026 23:05:42 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bbf4c4a724c31507c7e2931b0691e7d4259ee953f87247184ab605b9cbd1ced`  
		Last Modified: Sat, 26 Dec 2026 23:05:43 GMT  
		Size: 554.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3d3fe28a5ef5ba94f2b43b852c5b5f9c79cd0186288bcba3f971f02f80b920d`  
		Last Modified: Sat, 26 Dec 2026 23:05:43 GMT  
		Size: 594.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec754976fe679b165b07dcd6fa24f284f63967cc586bcd034aa4446974ca0b88`  
		Last Modified: Sat, 26 Dec 2026 23:05:44 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:94a91f772c55d2507d1e53b26cc1a3cc7ac37308770da50021b18556e3991526
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53297919 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b21a2a8e34e64d5ae617e917755a0fd38360bac58683c0f713334dcd6bdf8ccd`

```dockerfile
```

-	Layers:
	-	`sha256:3cec24ea5f3d83df731b01de9d28a0906d384ecde755d3646fbe6cfcd5705c4c`  
		Last Modified: Sat, 26 Dec 2026 23:05:44 GMT  
		Size: 53.3 MB (53270570 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6fd3f1b6976fee50634b3c6ab2bc10e817787584c334e5d039d10b81a5cde0ba`  
		Last Modified: Sat, 26 Dec 2026 23:05:40 GMT  
		Size: 27.3 KB (27349 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0` - linux; ppc64le

```console
$ docker pull odoo@sha256:44a1af71eafe5cd473d0b4c6d962bd4c69df14c13010a6aae3ce5e79d6259e76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **723.1 MB (723072740 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:056a4d4f8b0fb95a3e3a53f15768bbcbc0c334981d5414ca82ced45d960bb050`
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
# Sat, 26 Dec 2026 23:18:13 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 23:18:13 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 23:18:13 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 23:18:13 GMT
ARG TARGETARCH=ppc64le
# Sat, 26 Dec 2026 23:18:13 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 23:18:40 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
ENV ODOO_VERSION=19.0
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
# Sat, 26 Dec 2026 23:25:44 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:25:46 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:25:46 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:25:46 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
USER odoo
# Sat, 26 Dec 2026 23:25:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:25:46 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3ecf7870cc26ff03fb769d62cbc7e52ed902e66013b388711b33d6cd5bd6ea`  
		Last Modified: Sat, 26 Dec 2026 23:30:18 GMT  
		Size: 249.4 MB (249407293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:452572316bb2cb2ee5e9a32f890595a6032198a0adef177df2c6a0a590e9437c`  
		Last Modified: Sat, 26 Dec 2026 23:30:09 GMT  
		Size: 17.3 MB (17345440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc081c6dbc95480dcf8831b5ddda92dc65c46d4963c5223d176c815363d97778`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 887.1 KB (887084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:197f15e709d1aeca053ab67ed27adedac3e20104292480ca21c9f88e5fe73e45`  
		Last Modified: Sat, 26 Dec 2026 23:30:21 GMT  
		Size: 421.0 MB (421019402 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8a8322e620b89cff02d393db787e39766a9ea6b26c7a9dad9b60d3dc6ad558b`  
		Last Modified: Sat, 26 Dec 2026 23:30:09 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27426ba6f07225d19755f723f04f9eae045f851b0d2bedb2c4b0ebce9d41be6a`  
		Last Modified: Sat, 26 Dec 2026 23:30:10 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce50ceb3f42dd4ddad88864bfdaf85bc0736b0d3237bc083b5b9f11661d2fc36`  
		Last Modified: Sat, 26 Dec 2026 23:30:10 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b852a4e860f127f161692608365fa93f75bc85b804f0c50bcd00015117b86636`  
		Last Modified: Sat, 26 Dec 2026 23:30:11 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:b19b6112c36778205d1ae33e42a4f0871ca6f3aef05bb11fe16432125c4f5d24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53298915 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f4832a92fff71155495eec03cb06861f558aaaca55b9e88d687d7d17707b697`

```dockerfile
```

-	Layers:
	-	`sha256:ed9c0fd6d4fb9f382c51288d5bc29e4e268a321215139948c2c865cdea7ca92d`  
		Last Modified: Sat, 26 Dec 2026 23:30:11 GMT  
		Size: 53.3 MB (53271662 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dcb5f301adbb0af70fd9aed62f073f9621e34bef5b39382e9fdd4652b561a143`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19.0-20261223`

```console
$ docker pull odoo@sha256:ecba90513ed3f4e79e062abd52ce049391a958c2a243084ef12aec2a1d2876e2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:19.0-20261223` - linux; amd64

```console
$ docker pull odoo@sha256:08ac084129cd1c26b146134413815016f5f8e54a83e03a4df1f59d3c7c638e40
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **706.5 MB (706474439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9d9baef7341cee7044a28c0ee1e2f1c7a6ef65afbec82b7780def6f7b2d4cd2`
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
# Sat, 26 Dec 2026 22:57:36 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:57:36 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:57:36 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:57:36 GMT
ARG TARGETARCH=amd64
# Sat, 26 Dec 2026 22:57:36 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:57:50 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:50 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:50 GMT
ENV ODOO_VERSION=19.0
# Sat, 26 Dec 2026 23:00:50 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:00:50 GMT
ARG ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
# Sat, 26 Dec 2026 23:02:16 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:02:16 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:02:16 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:02:17 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:02:17 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:02:17 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:02:17 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:02:17 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:02:17 GMT
USER odoo
# Sat, 26 Dec 2026 23:02:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:02:17 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f3d54f6d4879b277cf17af215536211554ce2e94766b69c6b1e0d092d1420a2`  
		Last Modified: Sat, 26 Dec 2026 23:04:05 GMT  
		Size: 238.8 MB (238758861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8399f75614b2c4ada438fe9ae3d150cc5e75dc6bc61af0995bc31a812b39c034`  
		Last Modified: Sat, 26 Dec 2026 23:03:56 GMT  
		Size: 16.7 MB (16675196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d53cab4208370c6bf0bc02000f39bc9ca037a5f85a558988f3184ff168edeed`  
		Last Modified: Sat, 26 Dec 2026 23:03:55 GMT  
		Size: 886.1 KB (886113 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74eae4375ce485db9db81a8c3aad76a69d3d571014130aaf7074fc10be0ce47b`  
		Last Modified: Sat, 26 Dec 2026 23:04:08 GMT  
		Size: 420.4 MB (420355697 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9d12f6c255a45362fa4ff8dcb70d2c04a3d3591b12a3f8a9c92daadaefaf446`  
		Last Modified: Sat, 26 Dec 2026 23:03:56 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdd4a30bfddabb78c1dc6c14bd3458e25793e3809dbfbeed0d310226ef079106`  
		Last Modified: Sat, 26 Dec 2026 23:03:58 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:713183dd2c5fe352b99f762c74110dfe673c4557fed02567c1aed155e2d0b816`  
		Last Modified: Sat, 26 Dec 2026 23:03:58 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6330769134ff8bde49989de83e5c94a48fae84004f607cae462197b98943d579`  
		Last Modified: Sat, 26 Dec 2026 23:03:59 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0-20261223` - unknown; unknown

```console
$ docker pull odoo@sha256:eceedbc573b078a0495208d927e0e45cf6e4bccf3a582773f560fe47542135eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53290495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e583b5dbde1b349fb41dae42670aaed19e9520ca2204accf434b13a34707f6bd`

```dockerfile
```

-	Layers:
	-	`sha256:c41a1dbdb5495d4708aa20fd1e13f3f6ec5aa7e27146e9996dc333a9958cbc1c`  
		Last Modified: Sat, 26 Dec 2026 23:03:58 GMT  
		Size: 53.3 MB (53263298 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:03a04917885bfb14b970ec280b020abddadbc8988e9259d0eee5ebe164f9503b`  
		Last Modified: Sat, 26 Dec 2026 23:03:55 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0-20261223` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:a8cf0d89a85c87ae374dfba2f43f3d3c55a5937cca06125f46b000df0d97315e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **702.9 MB (702917829 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f46bd3c2d6748172919464e550504d839038760fe5eb1050c2590442e434772`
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
# Sat, 26 Dec 2026 22:59:31 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:59:31 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:59:31 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:59:31 GMT
ARG TARGETARCH=arm64
# Sat, 26 Dec 2026 22:59:31 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:59:39 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
ENV ODOO_VERSION=19.0
# Sat, 26 Dec 2026 23:02:23 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:02:23 GMT
ARG ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
# Sat, 26 Dec 2026 23:03:55 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:03:55 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:03:55 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:03:55 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:03:55 GMT
USER odoo
# Sat, 26 Dec 2026 23:03:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:03:55 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21d6feecf29ab086437234d20a681826f607211c2661d5f4ed904489c3ec3750`  
		Last Modified: Sat, 26 Dec 2026 23:05:49 GMT  
		Size: 236.2 MB (236226834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ac58040dcb4e00a7a2d8a48b55b39866622966f78161315c558a8517037258`  
		Last Modified: Sat, 26 Dec 2026 23:05:42 GMT  
		Size: 16.6 MB (16620190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1868a11688d03079d9ab444381753f5a3e617b9d55950c9782b426832051deb4`  
		Last Modified: Sat, 26 Dec 2026 23:05:40 GMT  
		Size: 886.1 KB (886057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eedca5e54c8694a604501c6ec263678adacdc493f2d2e5034a474d78ed19e1e`  
		Last Modified: Sat, 26 Dec 2026 23:05:52 GMT  
		Size: 420.2 MB (420214292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91c2c5f95eda872447b5e44b52e4336ed024eb945113db85615fe781edd7efa4`  
		Last Modified: Sat, 26 Dec 2026 23:05:42 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bbf4c4a724c31507c7e2931b0691e7d4259ee953f87247184ab605b9cbd1ced`  
		Last Modified: Sat, 26 Dec 2026 23:05:43 GMT  
		Size: 554.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3d3fe28a5ef5ba94f2b43b852c5b5f9c79cd0186288bcba3f971f02f80b920d`  
		Last Modified: Sat, 26 Dec 2026 23:05:43 GMT  
		Size: 594.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec754976fe679b165b07dcd6fa24f284f63967cc586bcd034aa4446974ca0b88`  
		Last Modified: Sat, 26 Dec 2026 23:05:44 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0-20261223` - unknown; unknown

```console
$ docker pull odoo@sha256:94a91f772c55d2507d1e53b26cc1a3cc7ac37308770da50021b18556e3991526
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53297919 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b21a2a8e34e64d5ae617e917755a0fd38360bac58683c0f713334dcd6bdf8ccd`

```dockerfile
```

-	Layers:
	-	`sha256:3cec24ea5f3d83df731b01de9d28a0906d384ecde755d3646fbe6cfcd5705c4c`  
		Last Modified: Sat, 26 Dec 2026 23:05:44 GMT  
		Size: 53.3 MB (53270570 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6fd3f1b6976fee50634b3c6ab2bc10e817787584c334e5d039d10b81a5cde0ba`  
		Last Modified: Sat, 26 Dec 2026 23:05:40 GMT  
		Size: 27.3 KB (27349 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0-20261223` - linux; ppc64le

```console
$ docker pull odoo@sha256:44a1af71eafe5cd473d0b4c6d962bd4c69df14c13010a6aae3ce5e79d6259e76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **723.1 MB (723072740 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:056a4d4f8b0fb95a3e3a53f15768bbcbc0c334981d5414ca82ced45d960bb050`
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
# Sat, 26 Dec 2026 23:18:13 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 23:18:13 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 23:18:13 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 23:18:13 GMT
ARG TARGETARCH=ppc64le
# Sat, 26 Dec 2026 23:18:13 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 23:18:40 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
ENV ODOO_VERSION=19.0
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
# Sat, 26 Dec 2026 23:25:44 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=b3b2c02bc7268a096bcbb946ec6608c04a833376
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:25:46 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:25:46 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:25:46 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:25:46 GMT
USER odoo
# Sat, 26 Dec 2026 23:25:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:25:46 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3ecf7870cc26ff03fb769d62cbc7e52ed902e66013b388711b33d6cd5bd6ea`  
		Last Modified: Sat, 26 Dec 2026 23:30:18 GMT  
		Size: 249.4 MB (249407293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:452572316bb2cb2ee5e9a32f890595a6032198a0adef177df2c6a0a590e9437c`  
		Last Modified: Sat, 26 Dec 2026 23:30:09 GMT  
		Size: 17.3 MB (17345440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc081c6dbc95480dcf8831b5ddda92dc65c46d4963c5223d176c815363d97778`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 887.1 KB (887084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:197f15e709d1aeca053ab67ed27adedac3e20104292480ca21c9f88e5fe73e45`  
		Last Modified: Sat, 26 Dec 2026 23:30:21 GMT  
		Size: 421.0 MB (421019402 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8a8322e620b89cff02d393db787e39766a9ea6b26c7a9dad9b60d3dc6ad558b`  
		Last Modified: Sat, 26 Dec 2026 23:30:09 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27426ba6f07225d19755f723f04f9eae045f851b0d2bedb2c4b0ebce9d41be6a`  
		Last Modified: Sat, 26 Dec 2026 23:30:10 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce50ceb3f42dd4ddad88864bfdaf85bc0736b0d3237bc083b5b9f11661d2fc36`  
		Last Modified: Sat, 26 Dec 2026 23:30:10 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b852a4e860f127f161692608365fa93f75bc85b804f0c50bcd00015117b86636`  
		Last Modified: Sat, 26 Dec 2026 23:30:11 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0-20261223` - unknown; unknown

```console
$ docker pull odoo@sha256:b19b6112c36778205d1ae33e42a4f0871ca6f3aef05bb11fe16432125c4f5d24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53298915 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f4832a92fff71155495eec03cb06861f558aaaca55b9e88d687d7d17707b697`

```dockerfile
```

-	Layers:
	-	`sha256:ed9c0fd6d4fb9f382c51288d5bc29e4e268a321215139948c2c865cdea7ca92d`  
		Last Modified: Sat, 26 Dec 2026 23:30:11 GMT  
		Size: 53.3 MB (53271662 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dcb5f301adbb0af70fd9aed62f073f9621e34bef5b39382e9fdd4652b561a143`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20`

```console
$ docker pull odoo@sha256:839a056252415d56c130ac520c2fdb0cca2d851ad6c9d5f5eccce94f047aa5be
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
$ docker pull odoo@sha256:ca8446e1fd474bce0717722c55eb063f1de77f488e9dd02cdfd0b6a87c952fbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **818.4 MB (818424308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30076cf31403b3373088ad114be716a0eccc6f83bb0654ad31bcc88879821969`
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
# Sat, 26 Dec 2026 22:57:36 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:57:36 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:57:36 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:57:36 GMT
ARG TARGETARCH=amd64
# Sat, 26 Dec 2026 22:57:36 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:57:50 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:52 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:52 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:00:52 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:00:52 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:02:22 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:02:23 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:02:23 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:02:23 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
USER odoo
# Sat, 26 Dec 2026 23:02:23 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:02:23 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae8bd362a6879097c6d7c4fd45bf079e635a99cb44760cf56a365fa344d9d99d`  
		Last Modified: Sat, 26 Dec 2026 23:04:23 GMT  
		Size: 238.8 MB (238758726 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37db5fe7e2b0d5e3c5f36314c8e29aa792ea589caea35c5e24c7e49c440f4cb7`  
		Last Modified: Sat, 26 Dec 2026 23:04:15 GMT  
		Size: 16.7 MB (16675165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b729b78cc2e484b9214e771046f7dc1552562d553b97d3d95159447bb1bbcee`  
		Last Modified: Sat, 26 Dec 2026 23:04:14 GMT  
		Size: 886.1 KB (886125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61cbbc75c71b8dd0a448d2eacad2a14ffab1e7d2c89f342b55b33f1091e4b7ea`  
		Last Modified: Sat, 26 Dec 2026 23:04:28 GMT  
		Size: 532.3 MB (532305700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22329c1c02fb9315fbf12b59b76c72373e4587399d5f5191b9c77d8c028232c4`  
		Last Modified: Sat, 26 Dec 2026 23:04:15 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d83a845260a29ff4c9eadcc7ad5b7083c49dd60c9ff9e0c0305fcc644bf9e1e`  
		Last Modified: Sat, 26 Dec 2026 23:04:17 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5246416971a6cb5931a3ce538127bbb8b1b9f476a35cfb1301dfa9b4cae35330`  
		Last Modified: Sat, 26 Dec 2026 23:04:17 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b610d176095a3d6557cef3db3b30ad439a1bdbe3fcff4f44c29fea9d3fccc897`  
		Last Modified: Sat, 26 Dec 2026 23:04:18 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:3e7398efa89e64da42221ce6d55e952c26b4d387318af123f7c5bb03d331ef6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56732678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9bf044f494979ce925f65177500ab42b201074c239acde9edc2cacf41711d4b`

```dockerfile
```

-	Layers:
	-	`sha256:1af513634000b7f195a192475beeff819411ad811ff7832cfdef053eecab64e7`  
		Last Modified: Sat, 26 Dec 2026 23:04:18 GMT  
		Size: 56.7 MB (56705187 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25319b5a79ecb15bec8249ddea256db3d08d40718cc96ac56e649b4901d1545a`  
		Last Modified: Sat, 26 Dec 2026 23:04:14 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:43bf5ab3110073c10c42846589e0221e5ef130021919533f80f0abcbcd7db4b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **814.9 MB (814876221 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5da64f49d237a7414163d5f064ff8fb1a90edd9e8588ac2aee68238b962d9de2`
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
# Sat, 26 Dec 2026 22:59:31 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:59:31 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:59:31 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:59:31 GMT
ARG TARGETARCH=arm64
# Sat, 26 Dec 2026 22:59:31 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:59:40 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:26 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:26 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:02:26 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:02:26 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:04:02 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:04:03 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:04:03 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:04:03 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
USER odoo
# Sat, 26 Dec 2026 23:04:03 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:04:03 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c16af4b6d25f2b3cf1dd5b78c2fc2afd6f4a930056dedd33b9029ced5105101e`  
		Last Modified: Sat, 26 Dec 2026 23:06:38 GMT  
		Size: 236.2 MB (236227522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4f2f364c9c88de722f63ef0d0f3cc3dada7f4679d4185cb212d4b199a16f69b`  
		Last Modified: Sat, 26 Dec 2026 23:06:31 GMT  
		Size: 16.6 MB (16620197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c590b1190449dd8a05aed5c0d7b7d13a355faf2b482424e2dc8375f64bb1827`  
		Last Modified: Sat, 26 Dec 2026 23:06:30 GMT  
		Size: 886.1 KB (886131 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82a68b162422a1daf2e4807a759f75afdabd96b9306fe9dc2083e2cad05bd259`  
		Last Modified: Sat, 26 Dec 2026 23:06:43 GMT  
		Size: 532.2 MB (532171892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733073bdb8e555e8d2f2d9d7447e3b1f971e8380bca36a0ac14ad83dde9a772c`  
		Last Modified: Sat, 26 Dec 2026 23:06:31 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a642edc2fb6ede7da9c8c301c1037cfbfacc93af6dcf09a3c66b325b0527ea7`  
		Last Modified: Sat, 26 Dec 2026 23:06:32 GMT  
		Size: 565.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67228c42ff90f31b3203019ba54b23f74ca6f2973ae7f70be63ba0ffdb7c57ed`  
		Last Modified: Sat, 26 Dec 2026 23:06:33 GMT  
		Size: 605.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223e38dee2624a8f8169949c722e545b77169f631bfa49071ff0c2f416aee9e2`  
		Last Modified: Sat, 26 Dec 2026 23:06:34 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:88a3d14ff03939f08d81f6f78173fff28be1f49b19e12cd8677f6c87c87e7794
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56740126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e281ec43f32f1532a1fc322467f5be59723ea6ba5be22cc4ba8b37af1f45cc01`

```dockerfile
```

-	Layers:
	-	`sha256:0917cce390189009a0896712331aef2fdcbff8f24e77e0d61666e8ec4180611a`  
		Last Modified: Sat, 26 Dec 2026 23:06:33 GMT  
		Size: 56.7 MB (56712471 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a6d3b5cda2ec8de24894f4f086af8528fa2e0bb91ab1c52fe5652a4622dda17`  
		Last Modified: Sat, 26 Dec 2026 23:06:30 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20` - linux; ppc64le

```console
$ docker pull odoo@sha256:5c57ef14045dc80ccd06c0d28978e63953ad9571f2e1581e83084d7bb57fc13a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **835.1 MB (835054855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe49eed82cc52b47bacc1b2483880c4b85059d771240238a4c52c4ed8213b4e0`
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
# Sat, 26 Dec 2026 23:18:13 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 23:18:13 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 23:18:13 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 23:18:13 GMT
ARG TARGETARCH=ppc64le
# Sat, 26 Dec 2026 23:18:13 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 23:18:40 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:25:49 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:25:50 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:25:51 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:25:51 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:25:51 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
USER odoo
# Sat, 26 Dec 2026 23:25:51 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:25:51 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3ecf7870cc26ff03fb769d62cbc7e52ed902e66013b388711b33d6cd5bd6ea`  
		Last Modified: Sat, 26 Dec 2026 23:30:18 GMT  
		Size: 249.4 MB (249407293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:452572316bb2cb2ee5e9a32f890595a6032198a0adef177df2c6a0a590e9437c`  
		Last Modified: Sat, 26 Dec 2026 23:30:09 GMT  
		Size: 17.3 MB (17345440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc081c6dbc95480dcf8831b5ddda92dc65c46d4963c5223d176c815363d97778`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 887.1 KB (887084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28b34fe80b988a23973b6037db72d271e0e899571269cc47fb04841e1543af32`  
		Last Modified: Sat, 26 Dec 2026 23:30:52 GMT  
		Size: 533.0 MB (533001497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba696cda8b4d678b363d568fa6d26c08a983b1125fd64366d28438299af71409`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f4f5b50caa5c0b5bd468f1204242b13fc76ce7650fc29adb6867ba609344e8e`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27809b9541011221930b4977e15f718a13194a8287ed9e5753699654d2e0c6b7`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c81faf5c4080ed46a184d98b0d33bfc3e0e80260b917659426fe263c1e2c9c8e`  
		Last Modified: Sat, 26 Dec 2026 23:30:42 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:eb71b08d8081b7324e413c976bf0b577ff45faf32fb7aeec8a96f584269dcf19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56741110 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d45fc4ad24b3e08a2cb7ebf975c35e27efaad303b83c56c6fd7e911711fc69e6`

```dockerfile
```

-	Layers:
	-	`sha256:4e5f445019ed672a0830af7c0ce29233836017f84b388a23624734d4a1427286`  
		Last Modified: Sat, 26 Dec 2026 23:30:43 GMT  
		Size: 56.7 MB (56713557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ffdd4f6e3ca568222b0003ca08f906a3484852fdbf0fd5a665598c726595b4d7`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20.0`

```console
$ docker pull odoo@sha256:839a056252415d56c130ac520c2fdb0cca2d851ad6c9d5f5eccce94f047aa5be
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
$ docker pull odoo@sha256:ca8446e1fd474bce0717722c55eb063f1de77f488e9dd02cdfd0b6a87c952fbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **818.4 MB (818424308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30076cf31403b3373088ad114be716a0eccc6f83bb0654ad31bcc88879821969`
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
# Sat, 26 Dec 2026 22:57:36 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:57:36 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:57:36 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:57:36 GMT
ARG TARGETARCH=amd64
# Sat, 26 Dec 2026 22:57:36 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:57:50 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:52 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:52 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:00:52 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:00:52 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:02:22 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:02:23 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:02:23 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:02:23 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
USER odoo
# Sat, 26 Dec 2026 23:02:23 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:02:23 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae8bd362a6879097c6d7c4fd45bf079e635a99cb44760cf56a365fa344d9d99d`  
		Last Modified: Sat, 26 Dec 2026 23:04:23 GMT  
		Size: 238.8 MB (238758726 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37db5fe7e2b0d5e3c5f36314c8e29aa792ea589caea35c5e24c7e49c440f4cb7`  
		Last Modified: Sat, 26 Dec 2026 23:04:15 GMT  
		Size: 16.7 MB (16675165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b729b78cc2e484b9214e771046f7dc1552562d553b97d3d95159447bb1bbcee`  
		Last Modified: Sat, 26 Dec 2026 23:04:14 GMT  
		Size: 886.1 KB (886125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61cbbc75c71b8dd0a448d2eacad2a14ffab1e7d2c89f342b55b33f1091e4b7ea`  
		Last Modified: Sat, 26 Dec 2026 23:04:28 GMT  
		Size: 532.3 MB (532305700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22329c1c02fb9315fbf12b59b76c72373e4587399d5f5191b9c77d8c028232c4`  
		Last Modified: Sat, 26 Dec 2026 23:04:15 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d83a845260a29ff4c9eadcc7ad5b7083c49dd60c9ff9e0c0305fcc644bf9e1e`  
		Last Modified: Sat, 26 Dec 2026 23:04:17 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5246416971a6cb5931a3ce538127bbb8b1b9f476a35cfb1301dfa9b4cae35330`  
		Last Modified: Sat, 26 Dec 2026 23:04:17 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b610d176095a3d6557cef3db3b30ad439a1bdbe3fcff4f44c29fea9d3fccc897`  
		Last Modified: Sat, 26 Dec 2026 23:04:18 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:3e7398efa89e64da42221ce6d55e952c26b4d387318af123f7c5bb03d331ef6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56732678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9bf044f494979ce925f65177500ab42b201074c239acde9edc2cacf41711d4b`

```dockerfile
```

-	Layers:
	-	`sha256:1af513634000b7f195a192475beeff819411ad811ff7832cfdef053eecab64e7`  
		Last Modified: Sat, 26 Dec 2026 23:04:18 GMT  
		Size: 56.7 MB (56705187 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25319b5a79ecb15bec8249ddea256db3d08d40718cc96ac56e649b4901d1545a`  
		Last Modified: Sat, 26 Dec 2026 23:04:14 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:43bf5ab3110073c10c42846589e0221e5ef130021919533f80f0abcbcd7db4b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **814.9 MB (814876221 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5da64f49d237a7414163d5f064ff8fb1a90edd9e8588ac2aee68238b962d9de2`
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
# Sat, 26 Dec 2026 22:59:31 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:59:31 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:59:31 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:59:31 GMT
ARG TARGETARCH=arm64
# Sat, 26 Dec 2026 22:59:31 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:59:40 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:26 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:26 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:02:26 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:02:26 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:04:02 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:04:03 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:04:03 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:04:03 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
USER odoo
# Sat, 26 Dec 2026 23:04:03 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:04:03 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c16af4b6d25f2b3cf1dd5b78c2fc2afd6f4a930056dedd33b9029ced5105101e`  
		Last Modified: Sat, 26 Dec 2026 23:06:38 GMT  
		Size: 236.2 MB (236227522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4f2f364c9c88de722f63ef0d0f3cc3dada7f4679d4185cb212d4b199a16f69b`  
		Last Modified: Sat, 26 Dec 2026 23:06:31 GMT  
		Size: 16.6 MB (16620197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c590b1190449dd8a05aed5c0d7b7d13a355faf2b482424e2dc8375f64bb1827`  
		Last Modified: Sat, 26 Dec 2026 23:06:30 GMT  
		Size: 886.1 KB (886131 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82a68b162422a1daf2e4807a759f75afdabd96b9306fe9dc2083e2cad05bd259`  
		Last Modified: Sat, 26 Dec 2026 23:06:43 GMT  
		Size: 532.2 MB (532171892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733073bdb8e555e8d2f2d9d7447e3b1f971e8380bca36a0ac14ad83dde9a772c`  
		Last Modified: Sat, 26 Dec 2026 23:06:31 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a642edc2fb6ede7da9c8c301c1037cfbfacc93af6dcf09a3c66b325b0527ea7`  
		Last Modified: Sat, 26 Dec 2026 23:06:32 GMT  
		Size: 565.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67228c42ff90f31b3203019ba54b23f74ca6f2973ae7f70be63ba0ffdb7c57ed`  
		Last Modified: Sat, 26 Dec 2026 23:06:33 GMT  
		Size: 605.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223e38dee2624a8f8169949c722e545b77169f631bfa49071ff0c2f416aee9e2`  
		Last Modified: Sat, 26 Dec 2026 23:06:34 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:88a3d14ff03939f08d81f6f78173fff28be1f49b19e12cd8677f6c87c87e7794
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56740126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e281ec43f32f1532a1fc322467f5be59723ea6ba5be22cc4ba8b37af1f45cc01`

```dockerfile
```

-	Layers:
	-	`sha256:0917cce390189009a0896712331aef2fdcbff8f24e77e0d61666e8ec4180611a`  
		Last Modified: Sat, 26 Dec 2026 23:06:33 GMT  
		Size: 56.7 MB (56712471 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a6d3b5cda2ec8de24894f4f086af8528fa2e0bb91ab1c52fe5652a4622dda17`  
		Last Modified: Sat, 26 Dec 2026 23:06:30 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0` - linux; ppc64le

```console
$ docker pull odoo@sha256:5c57ef14045dc80ccd06c0d28978e63953ad9571f2e1581e83084d7bb57fc13a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **835.1 MB (835054855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe49eed82cc52b47bacc1b2483880c4b85059d771240238a4c52c4ed8213b4e0`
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
# Sat, 26 Dec 2026 23:18:13 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 23:18:13 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 23:18:13 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 23:18:13 GMT
ARG TARGETARCH=ppc64le
# Sat, 26 Dec 2026 23:18:13 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 23:18:40 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:25:49 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:25:50 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:25:51 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:25:51 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:25:51 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
USER odoo
# Sat, 26 Dec 2026 23:25:51 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:25:51 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3ecf7870cc26ff03fb769d62cbc7e52ed902e66013b388711b33d6cd5bd6ea`  
		Last Modified: Sat, 26 Dec 2026 23:30:18 GMT  
		Size: 249.4 MB (249407293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:452572316bb2cb2ee5e9a32f890595a6032198a0adef177df2c6a0a590e9437c`  
		Last Modified: Sat, 26 Dec 2026 23:30:09 GMT  
		Size: 17.3 MB (17345440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc081c6dbc95480dcf8831b5ddda92dc65c46d4963c5223d176c815363d97778`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 887.1 KB (887084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28b34fe80b988a23973b6037db72d271e0e899571269cc47fb04841e1543af32`  
		Last Modified: Sat, 26 Dec 2026 23:30:52 GMT  
		Size: 533.0 MB (533001497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba696cda8b4d678b363d568fa6d26c08a983b1125fd64366d28438299af71409`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f4f5b50caa5c0b5bd468f1204242b13fc76ce7650fc29adb6867ba609344e8e`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27809b9541011221930b4977e15f718a13194a8287ed9e5753699654d2e0c6b7`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c81faf5c4080ed46a184d98b0d33bfc3e0e80260b917659426fe263c1e2c9c8e`  
		Last Modified: Sat, 26 Dec 2026 23:30:42 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:eb71b08d8081b7324e413c976bf0b577ff45faf32fb7aeec8a96f584269dcf19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56741110 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d45fc4ad24b3e08a2cb7ebf975c35e27efaad303b83c56c6fd7e911711fc69e6`

```dockerfile
```

-	Layers:
	-	`sha256:4e5f445019ed672a0830af7c0ce29233836017f84b388a23624734d4a1427286`  
		Last Modified: Sat, 26 Dec 2026 23:30:43 GMT  
		Size: 56.7 MB (56713557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ffdd4f6e3ca568222b0003ca08f906a3484852fdbf0fd5a665598c726595b4d7`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20.0-20261223`

```console
$ docker pull odoo@sha256:839a056252415d56c130ac520c2fdb0cca2d851ad6c9d5f5eccce94f047aa5be
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:20.0-20261223` - linux; amd64

```console
$ docker pull odoo@sha256:ca8446e1fd474bce0717722c55eb063f1de77f488e9dd02cdfd0b6a87c952fbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **818.4 MB (818424308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30076cf31403b3373088ad114be716a0eccc6f83bb0654ad31bcc88879821969`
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
# Sat, 26 Dec 2026 22:57:36 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:57:36 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:57:36 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:57:36 GMT
ARG TARGETARCH=amd64
# Sat, 26 Dec 2026 22:57:36 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:57:50 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:52 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:52 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:00:52 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:00:52 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:02:22 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:02:23 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:02:23 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:02:23 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
USER odoo
# Sat, 26 Dec 2026 23:02:23 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:02:23 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae8bd362a6879097c6d7c4fd45bf079e635a99cb44760cf56a365fa344d9d99d`  
		Last Modified: Sat, 26 Dec 2026 23:04:23 GMT  
		Size: 238.8 MB (238758726 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37db5fe7e2b0d5e3c5f36314c8e29aa792ea589caea35c5e24c7e49c440f4cb7`  
		Last Modified: Sat, 26 Dec 2026 23:04:15 GMT  
		Size: 16.7 MB (16675165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b729b78cc2e484b9214e771046f7dc1552562d553b97d3d95159447bb1bbcee`  
		Last Modified: Sat, 26 Dec 2026 23:04:14 GMT  
		Size: 886.1 KB (886125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61cbbc75c71b8dd0a448d2eacad2a14ffab1e7d2c89f342b55b33f1091e4b7ea`  
		Last Modified: Sat, 26 Dec 2026 23:04:28 GMT  
		Size: 532.3 MB (532305700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22329c1c02fb9315fbf12b59b76c72373e4587399d5f5191b9c77d8c028232c4`  
		Last Modified: Sat, 26 Dec 2026 23:04:15 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d83a845260a29ff4c9eadcc7ad5b7083c49dd60c9ff9e0c0305fcc644bf9e1e`  
		Last Modified: Sat, 26 Dec 2026 23:04:17 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5246416971a6cb5931a3ce538127bbb8b1b9f476a35cfb1301dfa9b4cae35330`  
		Last Modified: Sat, 26 Dec 2026 23:04:17 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b610d176095a3d6557cef3db3b30ad439a1bdbe3fcff4f44c29fea9d3fccc897`  
		Last Modified: Sat, 26 Dec 2026 23:04:18 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0-20261223` - unknown; unknown

```console
$ docker pull odoo@sha256:3e7398efa89e64da42221ce6d55e952c26b4d387318af123f7c5bb03d331ef6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56732678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9bf044f494979ce925f65177500ab42b201074c239acde9edc2cacf41711d4b`

```dockerfile
```

-	Layers:
	-	`sha256:1af513634000b7f195a192475beeff819411ad811ff7832cfdef053eecab64e7`  
		Last Modified: Sat, 26 Dec 2026 23:04:18 GMT  
		Size: 56.7 MB (56705187 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25319b5a79ecb15bec8249ddea256db3d08d40718cc96ac56e649b4901d1545a`  
		Last Modified: Sat, 26 Dec 2026 23:04:14 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0-20261223` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:43bf5ab3110073c10c42846589e0221e5ef130021919533f80f0abcbcd7db4b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **814.9 MB (814876221 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5da64f49d237a7414163d5f064ff8fb1a90edd9e8588ac2aee68238b962d9de2`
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
# Sat, 26 Dec 2026 22:59:31 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:59:31 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:59:31 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:59:31 GMT
ARG TARGETARCH=arm64
# Sat, 26 Dec 2026 22:59:31 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:59:40 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:26 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:26 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:02:26 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:02:26 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:04:02 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:04:03 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:04:03 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:04:03 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
USER odoo
# Sat, 26 Dec 2026 23:04:03 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:04:03 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c16af4b6d25f2b3cf1dd5b78c2fc2afd6f4a930056dedd33b9029ced5105101e`  
		Last Modified: Sat, 26 Dec 2026 23:06:38 GMT  
		Size: 236.2 MB (236227522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4f2f364c9c88de722f63ef0d0f3cc3dada7f4679d4185cb212d4b199a16f69b`  
		Last Modified: Sat, 26 Dec 2026 23:06:31 GMT  
		Size: 16.6 MB (16620197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c590b1190449dd8a05aed5c0d7b7d13a355faf2b482424e2dc8375f64bb1827`  
		Last Modified: Sat, 26 Dec 2026 23:06:30 GMT  
		Size: 886.1 KB (886131 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82a68b162422a1daf2e4807a759f75afdabd96b9306fe9dc2083e2cad05bd259`  
		Last Modified: Sat, 26 Dec 2026 23:06:43 GMT  
		Size: 532.2 MB (532171892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733073bdb8e555e8d2f2d9d7447e3b1f971e8380bca36a0ac14ad83dde9a772c`  
		Last Modified: Sat, 26 Dec 2026 23:06:31 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a642edc2fb6ede7da9c8c301c1037cfbfacc93af6dcf09a3c66b325b0527ea7`  
		Last Modified: Sat, 26 Dec 2026 23:06:32 GMT  
		Size: 565.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67228c42ff90f31b3203019ba54b23f74ca6f2973ae7f70be63ba0ffdb7c57ed`  
		Last Modified: Sat, 26 Dec 2026 23:06:33 GMT  
		Size: 605.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223e38dee2624a8f8169949c722e545b77169f631bfa49071ff0c2f416aee9e2`  
		Last Modified: Sat, 26 Dec 2026 23:06:34 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0-20261223` - unknown; unknown

```console
$ docker pull odoo@sha256:88a3d14ff03939f08d81f6f78173fff28be1f49b19e12cd8677f6c87c87e7794
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56740126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e281ec43f32f1532a1fc322467f5be59723ea6ba5be22cc4ba8b37af1f45cc01`

```dockerfile
```

-	Layers:
	-	`sha256:0917cce390189009a0896712331aef2fdcbff8f24e77e0d61666e8ec4180611a`  
		Last Modified: Sat, 26 Dec 2026 23:06:33 GMT  
		Size: 56.7 MB (56712471 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a6d3b5cda2ec8de24894f4f086af8528fa2e0bb91ab1c52fe5652a4622dda17`  
		Last Modified: Sat, 26 Dec 2026 23:06:30 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0-20261223` - linux; ppc64le

```console
$ docker pull odoo@sha256:5c57ef14045dc80ccd06c0d28978e63953ad9571f2e1581e83084d7bb57fc13a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **835.1 MB (835054855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe49eed82cc52b47bacc1b2483880c4b85059d771240238a4c52c4ed8213b4e0`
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
# Sat, 26 Dec 2026 23:18:13 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 23:18:13 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 23:18:13 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 23:18:13 GMT
ARG TARGETARCH=ppc64le
# Sat, 26 Dec 2026 23:18:13 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 23:18:40 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:25:49 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:25:50 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:25:51 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:25:51 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:25:51 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
USER odoo
# Sat, 26 Dec 2026 23:25:51 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:25:51 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3ecf7870cc26ff03fb769d62cbc7e52ed902e66013b388711b33d6cd5bd6ea`  
		Last Modified: Sat, 26 Dec 2026 23:30:18 GMT  
		Size: 249.4 MB (249407293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:452572316bb2cb2ee5e9a32f890595a6032198a0adef177df2c6a0a590e9437c`  
		Last Modified: Sat, 26 Dec 2026 23:30:09 GMT  
		Size: 17.3 MB (17345440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc081c6dbc95480dcf8831b5ddda92dc65c46d4963c5223d176c815363d97778`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 887.1 KB (887084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28b34fe80b988a23973b6037db72d271e0e899571269cc47fb04841e1543af32`  
		Last Modified: Sat, 26 Dec 2026 23:30:52 GMT  
		Size: 533.0 MB (533001497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba696cda8b4d678b363d568fa6d26c08a983b1125fd64366d28438299af71409`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f4f5b50caa5c0b5bd468f1204242b13fc76ce7650fc29adb6867ba609344e8e`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27809b9541011221930b4977e15f718a13194a8287ed9e5753699654d2e0c6b7`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c81faf5c4080ed46a184d98b0d33bfc3e0e80260b917659426fe263c1e2c9c8e`  
		Last Modified: Sat, 26 Dec 2026 23:30:42 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0-20261223` - unknown; unknown

```console
$ docker pull odoo@sha256:eb71b08d8081b7324e413c976bf0b577ff45faf32fb7aeec8a96f584269dcf19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56741110 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d45fc4ad24b3e08a2cb7ebf975c35e27efaad303b83c56c6fd7e911711fc69e6`

```dockerfile
```

-	Layers:
	-	`sha256:4e5f445019ed672a0830af7c0ce29233836017f84b388a23624734d4a1427286`  
		Last Modified: Sat, 26 Dec 2026 23:30:43 GMT  
		Size: 56.7 MB (56713557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ffdd4f6e3ca568222b0003ca08f906a3484852fdbf0fd5a665598c726595b4d7`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:latest`

```console
$ docker pull odoo@sha256:839a056252415d56c130ac520c2fdb0cca2d851ad6c9d5f5eccce94f047aa5be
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
$ docker pull odoo@sha256:ca8446e1fd474bce0717722c55eb063f1de77f488e9dd02cdfd0b6a87c952fbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **818.4 MB (818424308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30076cf31403b3373088ad114be716a0eccc6f83bb0654ad31bcc88879821969`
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
# Sat, 26 Dec 2026 22:57:36 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:57:36 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:57:36 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:57:36 GMT
ARG TARGETARCH=amd64
# Sat, 26 Dec 2026 22:57:36 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:57:50 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:52 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:52 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:00:52 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:00:52 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:02:22 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:02:23 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:02:23 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:02:23 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
USER odoo
# Sat, 26 Dec 2026 23:02:23 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:02:23 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae8bd362a6879097c6d7c4fd45bf079e635a99cb44760cf56a365fa344d9d99d`  
		Last Modified: Sat, 26 Dec 2026 23:04:23 GMT  
		Size: 238.8 MB (238758726 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37db5fe7e2b0d5e3c5f36314c8e29aa792ea589caea35c5e24c7e49c440f4cb7`  
		Last Modified: Sat, 26 Dec 2026 23:04:15 GMT  
		Size: 16.7 MB (16675165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b729b78cc2e484b9214e771046f7dc1552562d553b97d3d95159447bb1bbcee`  
		Last Modified: Sat, 26 Dec 2026 23:04:14 GMT  
		Size: 886.1 KB (886125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61cbbc75c71b8dd0a448d2eacad2a14ffab1e7d2c89f342b55b33f1091e4b7ea`  
		Last Modified: Sat, 26 Dec 2026 23:04:28 GMT  
		Size: 532.3 MB (532305700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22329c1c02fb9315fbf12b59b76c72373e4587399d5f5191b9c77d8c028232c4`  
		Last Modified: Sat, 26 Dec 2026 23:04:15 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d83a845260a29ff4c9eadcc7ad5b7083c49dd60c9ff9e0c0305fcc644bf9e1e`  
		Last Modified: Sat, 26 Dec 2026 23:04:17 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5246416971a6cb5931a3ce538127bbb8b1b9f476a35cfb1301dfa9b4cae35330`  
		Last Modified: Sat, 26 Dec 2026 23:04:17 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b610d176095a3d6557cef3db3b30ad439a1bdbe3fcff4f44c29fea9d3fccc897`  
		Last Modified: Sat, 26 Dec 2026 23:04:18 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:3e7398efa89e64da42221ce6d55e952c26b4d387318af123f7c5bb03d331ef6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56732678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9bf044f494979ce925f65177500ab42b201074c239acde9edc2cacf41711d4b`

```dockerfile
```

-	Layers:
	-	`sha256:1af513634000b7f195a192475beeff819411ad811ff7832cfdef053eecab64e7`  
		Last Modified: Sat, 26 Dec 2026 23:04:18 GMT  
		Size: 56.7 MB (56705187 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25319b5a79ecb15bec8249ddea256db3d08d40718cc96ac56e649b4901d1545a`  
		Last Modified: Sat, 26 Dec 2026 23:04:14 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:latest` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:43bf5ab3110073c10c42846589e0221e5ef130021919533f80f0abcbcd7db4b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **814.9 MB (814876221 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5da64f49d237a7414163d5f064ff8fb1a90edd9e8588ac2aee68238b962d9de2`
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
# Sat, 26 Dec 2026 22:59:31 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:59:31 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:59:31 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:59:31 GMT
ARG TARGETARCH=arm64
# Sat, 26 Dec 2026 22:59:31 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:59:40 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:26 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:26 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:02:26 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:02:26 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:04:02 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:04:03 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:04:03 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:04:03 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
USER odoo
# Sat, 26 Dec 2026 23:04:03 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:04:03 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c16af4b6d25f2b3cf1dd5b78c2fc2afd6f4a930056dedd33b9029ced5105101e`  
		Last Modified: Sat, 26 Dec 2026 23:06:38 GMT  
		Size: 236.2 MB (236227522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4f2f364c9c88de722f63ef0d0f3cc3dada7f4679d4185cb212d4b199a16f69b`  
		Last Modified: Sat, 26 Dec 2026 23:06:31 GMT  
		Size: 16.6 MB (16620197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c590b1190449dd8a05aed5c0d7b7d13a355faf2b482424e2dc8375f64bb1827`  
		Last Modified: Sat, 26 Dec 2026 23:06:30 GMT  
		Size: 886.1 KB (886131 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82a68b162422a1daf2e4807a759f75afdabd96b9306fe9dc2083e2cad05bd259`  
		Last Modified: Sat, 26 Dec 2026 23:06:43 GMT  
		Size: 532.2 MB (532171892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733073bdb8e555e8d2f2d9d7447e3b1f971e8380bca36a0ac14ad83dde9a772c`  
		Last Modified: Sat, 26 Dec 2026 23:06:31 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a642edc2fb6ede7da9c8c301c1037cfbfacc93af6dcf09a3c66b325b0527ea7`  
		Last Modified: Sat, 26 Dec 2026 23:06:32 GMT  
		Size: 565.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67228c42ff90f31b3203019ba54b23f74ca6f2973ae7f70be63ba0ffdb7c57ed`  
		Last Modified: Sat, 26 Dec 2026 23:06:33 GMT  
		Size: 605.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223e38dee2624a8f8169949c722e545b77169f631bfa49071ff0c2f416aee9e2`  
		Last Modified: Sat, 26 Dec 2026 23:06:34 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:88a3d14ff03939f08d81f6f78173fff28be1f49b19e12cd8677f6c87c87e7794
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56740126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e281ec43f32f1532a1fc322467f5be59723ea6ba5be22cc4ba8b37af1f45cc01`

```dockerfile
```

-	Layers:
	-	`sha256:0917cce390189009a0896712331aef2fdcbff8f24e77e0d61666e8ec4180611a`  
		Last Modified: Sat, 26 Dec 2026 23:06:33 GMT  
		Size: 56.7 MB (56712471 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a6d3b5cda2ec8de24894f4f086af8528fa2e0bb91ab1c52fe5652a4622dda17`  
		Last Modified: Sat, 26 Dec 2026 23:06:30 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:latest` - linux; ppc64le

```console
$ docker pull odoo@sha256:5c57ef14045dc80ccd06c0d28978e63953ad9571f2e1581e83084d7bb57fc13a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **835.1 MB (835054855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe49eed82cc52b47bacc1b2483880c4b85059d771240238a4c52c4ed8213b4e0`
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
# Sat, 26 Dec 2026 23:18:13 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 23:18:13 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 23:18:13 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 23:18:13 GMT
ARG TARGETARCH=ppc64le
# Sat, 26 Dec 2026 23:18:13 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 23:18:40 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:25:49 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:25:50 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:25:51 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:25:51 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:25:51 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
USER odoo
# Sat, 26 Dec 2026 23:25:51 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:25:51 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3ecf7870cc26ff03fb769d62cbc7e52ed902e66013b388711b33d6cd5bd6ea`  
		Last Modified: Sat, 26 Dec 2026 23:30:18 GMT  
		Size: 249.4 MB (249407293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:452572316bb2cb2ee5e9a32f890595a6032198a0adef177df2c6a0a590e9437c`  
		Last Modified: Sat, 26 Dec 2026 23:30:09 GMT  
		Size: 17.3 MB (17345440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc081c6dbc95480dcf8831b5ddda92dc65c46d4963c5223d176c815363d97778`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 887.1 KB (887084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28b34fe80b988a23973b6037db72d271e0e899571269cc47fb04841e1543af32`  
		Last Modified: Sat, 26 Dec 2026 23:30:52 GMT  
		Size: 533.0 MB (533001497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba696cda8b4d678b363d568fa6d26c08a983b1125fd64366d28438299af71409`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f4f5b50caa5c0b5bd468f1204242b13fc76ce7650fc29adb6867ba609344e8e`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27809b9541011221930b4977e15f718a13194a8287ed9e5753699654d2e0c6b7`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c81faf5c4080ed46a184d98b0d33bfc3e0e80260b917659426fe263c1e2c9c8e`  
		Last Modified: Sat, 26 Dec 2026 23:30:42 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:eb71b08d8081b7324e413c976bf0b577ff45faf32fb7aeec8a96f584269dcf19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56741110 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d45fc4ad24b3e08a2cb7ebf975c35e27efaad303b83c56c6fd7e911711fc69e6`

```dockerfile
```

-	Layers:
	-	`sha256:4e5f445019ed672a0830af7c0ce29233836017f84b388a23624734d4a1427286`  
		Last Modified: Sat, 26 Dec 2026 23:30:43 GMT  
		Size: 56.7 MB (56713557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ffdd4f6e3ca568222b0003ca08f906a3484852fdbf0fd5a665598c726595b4d7`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json
