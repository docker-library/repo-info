<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `odoo`

-	[`odoo:18`](#odoo18)
-	[`odoo:18.0`](#odoo180)
-	[`odoo:18.0-20261124`](#odoo180-20261124)
-	[`odoo:19`](#odoo19)
-	[`odoo:19.0`](#odoo190)
-	[`odoo:19.0-20261123`](#odoo190-20261123)
-	[`odoo:20`](#odoo20)
-	[`odoo:20.0`](#odoo200)
-	[`odoo:20.0-20261123`](#odoo200-20261123)
-	[`odoo:latest`](#odoolatest)

## `odoo:18`

```console
$ docker pull odoo@sha256:061cb1cfb8c43528992c5bc3c8376867637156da8fe76ff36cd63b51069d68ec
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
$ docker pull odoo@sha256:ce007de4da7a82c89ae24a4a4ff3ab3e035a8b09383492e12b5950def7686eff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **678.7 MB (678709798 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f3fa97516c16971e39c99cdb4c4aa9424ed89ffc13ca6d8dfc2d4ae3dac5eb4`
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
# Wed, 02 Dec 2026 05:18:25 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:25 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:25 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:25 GMT
ARG TARGETARCH=amd64
# Wed, 02 Dec 2026 05:18:25 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:30 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:30 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:30 GMT
ENV ODOO_VERSION=18.0
# Wed, 02 Dec 2026 05:19:30 GMT
ARG ODOO_RELEASE=20261124
# Wed, 02 Dec 2026 05:19:30 GMT
ARG ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
# Wed, 02 Dec 2026 05:20:20 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:21 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:21 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:21 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:21 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:21 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f565ae96b7276efffb208459e704c718332c9c672d2b7cc6ce76308a7abc57b`  
		Last Modified: Wed, 02 Dec 2026 05:21:46 GMT  
		Size: 241.1 MB (241137676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75bd9d2bba4e2fae41dece8a3762c32c82c2034b670bcd7d7435adf6db5dbcd3`  
		Last Modified: Wed, 02 Dec 2026 05:21:37 GMT  
		Size: 14.2 MB (14228497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e7aacbc7b20fb939595d45186a64f76be5b91a31251554a6f46ebcda52fd1d2`  
		Last Modified: Wed, 02 Dec 2026 05:21:36 GMT  
		Size: 882.1 KB (882112 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2639d0881fea8c8eccbd38c3f5a331c34bb8d02aff880535f9a29fa17a331aa5`  
		Last Modified: Wed, 02 Dec 2026 05:21:49 GMT  
		Size: 392.7 MB (392664894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9aa632385cff0d0044c82ead24d523ed8955768e45466367b33c7cdd326e702c`  
		Last Modified: Wed, 02 Dec 2026 05:21:38 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a84b2ffd359331e76aab5317ebcfa5c20fa358667407601886f899cf5ab16178`  
		Last Modified: Wed, 02 Dec 2026 05:21:39 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6f83951e7d18ca34f470723a15e7ca76fa420f8a49b23d352788ca8d2126468`  
		Last Modified: Wed, 02 Dec 2026 05:21:39 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d702a35e40a72d01b21af4d5b7567668e7b638100e34c9c75985794bd9157f2`  
		Last Modified: Wed, 02 Dec 2026 05:21:40 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:02060b9210c8aa686c15871dbce44a97d065c5b9caea48b888448027d43e4df7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44062238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b2f4dd93498248ac12be92eaeac734328a384b9da2305ecceb51728495d528f`

```dockerfile
```

-	Layers:
	-	`sha256:90464af10ac1abfad2ef41e977f994dcab5d24ed457c8286d5839dfdaa45bbb6`  
		Last Modified: Wed, 02 Dec 2026 05:21:39 GMT  
		Size: 44.0 MB (44035041 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f48aae220582e3ae38bbdb95275a95c23d71e6919833bfcf48dd89d9828f3521`  
		Last Modified: Wed, 02 Dec 2026 05:21:37 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:db289445b5cfae3784e9c2ac0cb773d5ed9548545159f2db977b9bd93bc21b58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **675.1 MB (675064207 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ef3747cbf8bc3c973cb443252dfa2bd66c800301a45239322c52d105cb681b7`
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
# Wed, 02 Dec 2026 05:18:20 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:20 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:20 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:20 GMT
ARG TARGETARCH=arm64
# Wed, 02 Dec 2026 05:18:20 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:27 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:23 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:23 GMT
ENV ODOO_VERSION=18.0
# Wed, 02 Dec 2026 05:19:23 GMT
ARG ODOO_RELEASE=20261124
# Wed, 02 Dec 2026 05:19:23 GMT
ARG ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
# Wed, 02 Dec 2026 05:20:25 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:26 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:26 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:26 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:26 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:26 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b276c1d70be0b6dadbf62610a357d847fbda2bd3969c56b1ae8250edefbdc125`  
		Last Modified: Wed, 02 Dec 2026 05:22:02 GMT  
		Size: 238.5 MB (238473441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1451baef5927b591a145b8c79bcfcefb3c420c1e5bf5ce49ad4a3b74714ad3a5`  
		Last Modified: Wed, 02 Dec 2026 05:21:54 GMT  
		Size: 14.2 MB (14206367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3313d90742e6adb88889e91e020f815a2ada99334b51efb8b471f3f292aa827`  
		Last Modified: Wed, 02 Dec 2026 05:21:53 GMT  
		Size: 882.2 KB (882249 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6fdc18da76844aaad21214475b171c4fc90bb1ea482b95341265e2ff15f1da5`  
		Last Modified: Wed, 02 Dec 2026 05:22:05 GMT  
		Size: 392.5 MB (392534978 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:706073597d83a92958192072c148957fa4cf5adce17181ac1f2e4431d5995c7d`  
		Last Modified: Wed, 02 Dec 2026 05:21:55 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c8dc457483a64544657eb632491e2735fa833123889e5edfaa7303eeaf28253`  
		Last Modified: Wed, 02 Dec 2026 05:21:56 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59a6679a569b54f1fdb95b6b79c24a75b067c20ba9f42ab7587c605bcc6c00b6`  
		Last Modified: Wed, 02 Dec 2026 05:21:56 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55bca85bda704b49d3a74a643ac2704a1c76279db2424a71960628f5bf03a53e`  
		Last Modified: Wed, 02 Dec 2026 05:21:57 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:42d968a6292fbddc7e47d8d8f59532349f821b1158c4b7bab2a4031e43d6f8d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44069661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0639694252791ae2002e77d0fb354026ae57d1c62bcf17a5123984d26de4e95e`

```dockerfile
```

-	Layers:
	-	`sha256:a40906e73c91afb467a74779a7d444608327c380bf0b0ec7cbb89eb634e60a5d`  
		Last Modified: Wed, 02 Dec 2026 05:21:56 GMT  
		Size: 44.0 MB (44042313 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4b9e07b05fc41c48a81a9801929d13eeef5daddc629dcff7fc1cdb6713837c90`  
		Last Modified: Wed, 02 Dec 2026 05:21:53 GMT  
		Size: 27.3 KB (27348 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18` - linux; ppc64le

```console
$ docker pull odoo@sha256:dc96103d2d86ea1de21ff8b747ade9dbbae90ddb9dba255cf72f625451b7352a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.5 MB (695473040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dee44b83189e89746be8418fa574d2f0d8c73cef270ca8e90ab8ed459713e893`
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
ARG ODOO_RELEASE=20261124
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
# Wed, 02 Dec 2026 06:07:43 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 06:07:44 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 06:07:45 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 06:07:46 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 06:07:46 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 06:07:46 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 06:07:46 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 06:07:47 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 06:07:47 GMT
USER odoo
# Wed, 02 Dec 2026 06:07:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 06:07:47 GMT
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
	-	`sha256:7b5fdda81079c1c5d20e6f708e6347b33f9153729f5a3d3fdf7d8693bc3dc7a0`  
		Last Modified: Wed, 02 Dec 2026 06:11:12 GMT  
		Size: 393.3 MB (393331576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7ba6aa1ba8fb99dba665e56608b42e591bb14a6b0a3b25f114db0e78af9547b`  
		Last Modified: Wed, 02 Dec 2026 06:11:03 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:956bc96b98b0e2a197db46e03f818210527b2eee5289eb23615a5527b882db87`  
		Last Modified: Wed, 02 Dec 2026 06:11:04 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c092d2e504a74e4f129c71cf4aff5a668b222d265c2e6589cac62ed977120351`  
		Last Modified: Wed, 02 Dec 2026 06:11:03 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65451a658400df28bb9053244a90e729f7f438d2af910d8a2f17495645947dc7`  
		Last Modified: Wed, 02 Dec 2026 06:11:05 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18` - unknown; unknown

```console
$ docker pull odoo@sha256:23255dcdcc682f3cc77077616db0408437fd3dd002c320e1b8b5ab11df808f60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44070658 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07fea06f4b465c52aa315d30987e81e9b07243b337f295c1a2b37820204151f0`

```dockerfile
```

-	Layers:
	-	`sha256:3d8a5e5d74eb13207118fb5132787d85f3de5b135e17abcab5ec2592ba32d5bc`  
		Last Modified: Wed, 02 Dec 2026 06:11:05 GMT  
		Size: 44.0 MB (44043405 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb636081d3fbf94a0b9af097428828f9759102b20a0a5d0c4fdadc00ce2d60ed`  
		Last Modified: Wed, 02 Dec 2026 06:11:03 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:18.0`

```console
$ docker pull odoo@sha256:061cb1cfb8c43528992c5bc3c8376867637156da8fe76ff36cd63b51069d68ec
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
$ docker pull odoo@sha256:ce007de4da7a82c89ae24a4a4ff3ab3e035a8b09383492e12b5950def7686eff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **678.7 MB (678709798 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f3fa97516c16971e39c99cdb4c4aa9424ed89ffc13ca6d8dfc2d4ae3dac5eb4`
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
# Wed, 02 Dec 2026 05:18:25 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:25 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:25 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:25 GMT
ARG TARGETARCH=amd64
# Wed, 02 Dec 2026 05:18:25 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:30 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:30 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:30 GMT
ENV ODOO_VERSION=18.0
# Wed, 02 Dec 2026 05:19:30 GMT
ARG ODOO_RELEASE=20261124
# Wed, 02 Dec 2026 05:19:30 GMT
ARG ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
# Wed, 02 Dec 2026 05:20:20 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:21 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:21 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:21 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:21 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:21 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f565ae96b7276efffb208459e704c718332c9c672d2b7cc6ce76308a7abc57b`  
		Last Modified: Wed, 02 Dec 2026 05:21:46 GMT  
		Size: 241.1 MB (241137676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75bd9d2bba4e2fae41dece8a3762c32c82c2034b670bcd7d7435adf6db5dbcd3`  
		Last Modified: Wed, 02 Dec 2026 05:21:37 GMT  
		Size: 14.2 MB (14228497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e7aacbc7b20fb939595d45186a64f76be5b91a31251554a6f46ebcda52fd1d2`  
		Last Modified: Wed, 02 Dec 2026 05:21:36 GMT  
		Size: 882.1 KB (882112 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2639d0881fea8c8eccbd38c3f5a331c34bb8d02aff880535f9a29fa17a331aa5`  
		Last Modified: Wed, 02 Dec 2026 05:21:49 GMT  
		Size: 392.7 MB (392664894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9aa632385cff0d0044c82ead24d523ed8955768e45466367b33c7cdd326e702c`  
		Last Modified: Wed, 02 Dec 2026 05:21:38 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a84b2ffd359331e76aab5317ebcfa5c20fa358667407601886f899cf5ab16178`  
		Last Modified: Wed, 02 Dec 2026 05:21:39 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6f83951e7d18ca34f470723a15e7ca76fa420f8a49b23d352788ca8d2126468`  
		Last Modified: Wed, 02 Dec 2026 05:21:39 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d702a35e40a72d01b21af4d5b7567668e7b638100e34c9c75985794bd9157f2`  
		Last Modified: Wed, 02 Dec 2026 05:21:40 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:02060b9210c8aa686c15871dbce44a97d065c5b9caea48b888448027d43e4df7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44062238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b2f4dd93498248ac12be92eaeac734328a384b9da2305ecceb51728495d528f`

```dockerfile
```

-	Layers:
	-	`sha256:90464af10ac1abfad2ef41e977f994dcab5d24ed457c8286d5839dfdaa45bbb6`  
		Last Modified: Wed, 02 Dec 2026 05:21:39 GMT  
		Size: 44.0 MB (44035041 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f48aae220582e3ae38bbdb95275a95c23d71e6919833bfcf48dd89d9828f3521`  
		Last Modified: Wed, 02 Dec 2026 05:21:37 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:db289445b5cfae3784e9c2ac0cb773d5ed9548545159f2db977b9bd93bc21b58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **675.1 MB (675064207 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ef3747cbf8bc3c973cb443252dfa2bd66c800301a45239322c52d105cb681b7`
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
# Wed, 02 Dec 2026 05:18:20 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:20 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:20 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:20 GMT
ARG TARGETARCH=arm64
# Wed, 02 Dec 2026 05:18:20 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:27 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:23 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:23 GMT
ENV ODOO_VERSION=18.0
# Wed, 02 Dec 2026 05:19:23 GMT
ARG ODOO_RELEASE=20261124
# Wed, 02 Dec 2026 05:19:23 GMT
ARG ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
# Wed, 02 Dec 2026 05:20:25 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:26 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:26 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:26 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:26 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:26 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b276c1d70be0b6dadbf62610a357d847fbda2bd3969c56b1ae8250edefbdc125`  
		Last Modified: Wed, 02 Dec 2026 05:22:02 GMT  
		Size: 238.5 MB (238473441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1451baef5927b591a145b8c79bcfcefb3c420c1e5bf5ce49ad4a3b74714ad3a5`  
		Last Modified: Wed, 02 Dec 2026 05:21:54 GMT  
		Size: 14.2 MB (14206367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3313d90742e6adb88889e91e020f815a2ada99334b51efb8b471f3f292aa827`  
		Last Modified: Wed, 02 Dec 2026 05:21:53 GMT  
		Size: 882.2 KB (882249 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6fdc18da76844aaad21214475b171c4fc90bb1ea482b95341265e2ff15f1da5`  
		Last Modified: Wed, 02 Dec 2026 05:22:05 GMT  
		Size: 392.5 MB (392534978 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:706073597d83a92958192072c148957fa4cf5adce17181ac1f2e4431d5995c7d`  
		Last Modified: Wed, 02 Dec 2026 05:21:55 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c8dc457483a64544657eb632491e2735fa833123889e5edfaa7303eeaf28253`  
		Last Modified: Wed, 02 Dec 2026 05:21:56 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59a6679a569b54f1fdb95b6b79c24a75b067c20ba9f42ab7587c605bcc6c00b6`  
		Last Modified: Wed, 02 Dec 2026 05:21:56 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55bca85bda704b49d3a74a643ac2704a1c76279db2424a71960628f5bf03a53e`  
		Last Modified: Wed, 02 Dec 2026 05:21:57 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:42d968a6292fbddc7e47d8d8f59532349f821b1158c4b7bab2a4031e43d6f8d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44069661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0639694252791ae2002e77d0fb354026ae57d1c62bcf17a5123984d26de4e95e`

```dockerfile
```

-	Layers:
	-	`sha256:a40906e73c91afb467a74779a7d444608327c380bf0b0ec7cbb89eb634e60a5d`  
		Last Modified: Wed, 02 Dec 2026 05:21:56 GMT  
		Size: 44.0 MB (44042313 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4b9e07b05fc41c48a81a9801929d13eeef5daddc629dcff7fc1cdb6713837c90`  
		Last Modified: Wed, 02 Dec 2026 05:21:53 GMT  
		Size: 27.3 KB (27348 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0` - linux; ppc64le

```console
$ docker pull odoo@sha256:dc96103d2d86ea1de21ff8b747ade9dbbae90ddb9dba255cf72f625451b7352a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.5 MB (695473040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dee44b83189e89746be8418fa574d2f0d8c73cef270ca8e90ab8ed459713e893`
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
ARG ODOO_RELEASE=20261124
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
# Wed, 02 Dec 2026 06:07:43 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 06:07:44 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 06:07:45 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 06:07:46 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 06:07:46 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 06:07:46 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 06:07:46 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 06:07:47 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 06:07:47 GMT
USER odoo
# Wed, 02 Dec 2026 06:07:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 06:07:47 GMT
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
	-	`sha256:7b5fdda81079c1c5d20e6f708e6347b33f9153729f5a3d3fdf7d8693bc3dc7a0`  
		Last Modified: Wed, 02 Dec 2026 06:11:12 GMT  
		Size: 393.3 MB (393331576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7ba6aa1ba8fb99dba665e56608b42e591bb14a6b0a3b25f114db0e78af9547b`  
		Last Modified: Wed, 02 Dec 2026 06:11:03 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:956bc96b98b0e2a197db46e03f818210527b2eee5289eb23615a5527b882db87`  
		Last Modified: Wed, 02 Dec 2026 06:11:04 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c092d2e504a74e4f129c71cf4aff5a668b222d265c2e6589cac62ed977120351`  
		Last Modified: Wed, 02 Dec 2026 06:11:03 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65451a658400df28bb9053244a90e729f7f438d2af910d8a2f17495645947dc7`  
		Last Modified: Wed, 02 Dec 2026 06:11:05 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0` - unknown; unknown

```console
$ docker pull odoo@sha256:23255dcdcc682f3cc77077616db0408437fd3dd002c320e1b8b5ab11df808f60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44070658 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07fea06f4b465c52aa315d30987e81e9b07243b337f295c1a2b37820204151f0`

```dockerfile
```

-	Layers:
	-	`sha256:3d8a5e5d74eb13207118fb5132787d85f3de5b135e17abcab5ec2592ba32d5bc`  
		Last Modified: Wed, 02 Dec 2026 06:11:05 GMT  
		Size: 44.0 MB (44043405 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb636081d3fbf94a0b9af097428828f9759102b20a0a5d0c4fdadc00ce2d60ed`  
		Last Modified: Wed, 02 Dec 2026 06:11:03 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:18.0-20261124`

```console
$ docker pull odoo@sha256:061cb1cfb8c43528992c5bc3c8376867637156da8fe76ff36cd63b51069d68ec
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:18.0-20261124` - linux; amd64

```console
$ docker pull odoo@sha256:ce007de4da7a82c89ae24a4a4ff3ab3e035a8b09383492e12b5950def7686eff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **678.7 MB (678709798 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f3fa97516c16971e39c99cdb4c4aa9424ed89ffc13ca6d8dfc2d4ae3dac5eb4`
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
# Wed, 02 Dec 2026 05:18:25 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:25 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:25 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:25 GMT
ARG TARGETARCH=amd64
# Wed, 02 Dec 2026 05:18:25 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:30 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:30 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:30 GMT
ENV ODOO_VERSION=18.0
# Wed, 02 Dec 2026 05:19:30 GMT
ARG ODOO_RELEASE=20261124
# Wed, 02 Dec 2026 05:19:30 GMT
ARG ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
# Wed, 02 Dec 2026 05:20:20 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:21 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:21 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:21 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:21 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:21 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:21 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f565ae96b7276efffb208459e704c718332c9c672d2b7cc6ce76308a7abc57b`  
		Last Modified: Wed, 02 Dec 2026 05:21:46 GMT  
		Size: 241.1 MB (241137676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75bd9d2bba4e2fae41dece8a3762c32c82c2034b670bcd7d7435adf6db5dbcd3`  
		Last Modified: Wed, 02 Dec 2026 05:21:37 GMT  
		Size: 14.2 MB (14228497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e7aacbc7b20fb939595d45186a64f76be5b91a31251554a6f46ebcda52fd1d2`  
		Last Modified: Wed, 02 Dec 2026 05:21:36 GMT  
		Size: 882.1 KB (882112 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2639d0881fea8c8eccbd38c3f5a331c34bb8d02aff880535f9a29fa17a331aa5`  
		Last Modified: Wed, 02 Dec 2026 05:21:49 GMT  
		Size: 392.7 MB (392664894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9aa632385cff0d0044c82ead24d523ed8955768e45466367b33c7cdd326e702c`  
		Last Modified: Wed, 02 Dec 2026 05:21:38 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a84b2ffd359331e76aab5317ebcfa5c20fa358667407601886f899cf5ab16178`  
		Last Modified: Wed, 02 Dec 2026 05:21:39 GMT  
		Size: 557.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6f83951e7d18ca34f470723a15e7ca76fa420f8a49b23d352788ca8d2126468`  
		Last Modified: Wed, 02 Dec 2026 05:21:39 GMT  
		Size: 597.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d702a35e40a72d01b21af4d5b7567668e7b638100e34c9c75985794bd9157f2`  
		Last Modified: Wed, 02 Dec 2026 05:21:40 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0-20261124` - unknown; unknown

```console
$ docker pull odoo@sha256:02060b9210c8aa686c15871dbce44a97d065c5b9caea48b888448027d43e4df7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44062238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b2f4dd93498248ac12be92eaeac734328a384b9da2305ecceb51728495d528f`

```dockerfile
```

-	Layers:
	-	`sha256:90464af10ac1abfad2ef41e977f994dcab5d24ed457c8286d5839dfdaa45bbb6`  
		Last Modified: Wed, 02 Dec 2026 05:21:39 GMT  
		Size: 44.0 MB (44035041 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f48aae220582e3ae38bbdb95275a95c23d71e6919833bfcf48dd89d9828f3521`  
		Last Modified: Wed, 02 Dec 2026 05:21:37 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0-20261124` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:db289445b5cfae3784e9c2ac0cb773d5ed9548545159f2db977b9bd93bc21b58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **675.1 MB (675064207 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ef3747cbf8bc3c973cb443252dfa2bd66c800301a45239322c52d105cb681b7`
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
# Wed, 02 Dec 2026 05:18:20 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:20 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:20 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:20 GMT
ARG TARGETARCH=arm64
# Wed, 02 Dec 2026 05:18:20 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:27 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:23 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:23 GMT
ENV ODOO_VERSION=18.0
# Wed, 02 Dec 2026 05:19:23 GMT
ARG ODOO_RELEASE=20261124
# Wed, 02 Dec 2026 05:19:23 GMT
ARG ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
# Wed, 02 Dec 2026 05:20:25 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:26 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:26 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:26 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:26 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:26 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:26 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b276c1d70be0b6dadbf62610a357d847fbda2bd3969c56b1ae8250edefbdc125`  
		Last Modified: Wed, 02 Dec 2026 05:22:02 GMT  
		Size: 238.5 MB (238473441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1451baef5927b591a145b8c79bcfcefb3c420c1e5bf5ce49ad4a3b74714ad3a5`  
		Last Modified: Wed, 02 Dec 2026 05:21:54 GMT  
		Size: 14.2 MB (14206367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3313d90742e6adb88889e91e020f815a2ada99334b51efb8b471f3f292aa827`  
		Last Modified: Wed, 02 Dec 2026 05:21:53 GMT  
		Size: 882.2 KB (882249 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6fdc18da76844aaad21214475b171c4fc90bb1ea482b95341265e2ff15f1da5`  
		Last Modified: Wed, 02 Dec 2026 05:22:05 GMT  
		Size: 392.5 MB (392534978 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:706073597d83a92958192072c148957fa4cf5adce17181ac1f2e4431d5995c7d`  
		Last Modified: Wed, 02 Dec 2026 05:21:55 GMT  
		Size: 767.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c8dc457483a64544657eb632491e2735fa833123889e5edfaa7303eeaf28253`  
		Last Modified: Wed, 02 Dec 2026 05:21:56 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59a6679a569b54f1fdb95b6b79c24a75b067c20ba9f42ab7587c605bcc6c00b6`  
		Last Modified: Wed, 02 Dec 2026 05:21:56 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55bca85bda704b49d3a74a643ac2704a1c76279db2424a71960628f5bf03a53e`  
		Last Modified: Wed, 02 Dec 2026 05:21:57 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0-20261124` - unknown; unknown

```console
$ docker pull odoo@sha256:42d968a6292fbddc7e47d8d8f59532349f821b1158c4b7bab2a4031e43d6f8d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44069661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0639694252791ae2002e77d0fb354026ae57d1c62bcf17a5123984d26de4e95e`

```dockerfile
```

-	Layers:
	-	`sha256:a40906e73c91afb467a74779a7d444608327c380bf0b0ec7cbb89eb634e60a5d`  
		Last Modified: Wed, 02 Dec 2026 05:21:56 GMT  
		Size: 44.0 MB (44042313 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4b9e07b05fc41c48a81a9801929d13eeef5daddc629dcff7fc1cdb6713837c90`  
		Last Modified: Wed, 02 Dec 2026 05:21:53 GMT  
		Size: 27.3 KB (27348 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:18.0-20261124` - linux; ppc64le

```console
$ docker pull odoo@sha256:dc96103d2d86ea1de21ff8b747ade9dbbae90ddb9dba255cf72f625451b7352a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.5 MB (695473040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dee44b83189e89746be8418fa574d2f0d8c73cef270ca8e90ab8ed459713e893`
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
ARG ODOO_RELEASE=20261124
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
# Wed, 02 Dec 2026 06:07:43 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 06:07:44 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 06:07:45 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 06:07:46 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261124 ODOO_SHA=e51908de8cf1e8f692c892db477761db5da4b5d1
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 06:07:46 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 06:07:46 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 06:07:46 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 06:07:47 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 06:07:47 GMT
USER odoo
# Wed, 02 Dec 2026 06:07:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 06:07:47 GMT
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
	-	`sha256:7b5fdda81079c1c5d20e6f708e6347b33f9153729f5a3d3fdf7d8693bc3dc7a0`  
		Last Modified: Wed, 02 Dec 2026 06:11:12 GMT  
		Size: 393.3 MB (393331576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7ba6aa1ba8fb99dba665e56608b42e591bb14a6b0a3b25f114db0e78af9547b`  
		Last Modified: Wed, 02 Dec 2026 06:11:03 GMT  
		Size: 766.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:956bc96b98b0e2a197db46e03f818210527b2eee5289eb23615a5527b882db87`  
		Last Modified: Wed, 02 Dec 2026 06:11:04 GMT  
		Size: 555.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c092d2e504a74e4f129c71cf4aff5a668b222d265c2e6589cac62ed977120351`  
		Last Modified: Wed, 02 Dec 2026 06:11:03 GMT  
		Size: 598.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65451a658400df28bb9053244a90e729f7f438d2af910d8a2f17495645947dc7`  
		Last Modified: Wed, 02 Dec 2026 06:11:05 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:18.0-20261124` - unknown; unknown

```console
$ docker pull odoo@sha256:23255dcdcc682f3cc77077616db0408437fd3dd002c320e1b8b5ab11df808f60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44070658 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07fea06f4b465c52aa315d30987e81e9b07243b337f295c1a2b37820204151f0`

```dockerfile
```

-	Layers:
	-	`sha256:3d8a5e5d74eb13207118fb5132787d85f3de5b135e17abcab5ec2592ba32d5bc`  
		Last Modified: Wed, 02 Dec 2026 06:11:05 GMT  
		Size: 44.0 MB (44043405 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb636081d3fbf94a0b9af097428828f9759102b20a0a5d0c4fdadc00ce2d60ed`  
		Last Modified: Wed, 02 Dec 2026 06:11:03 GMT  
		Size: 27.3 KB (27253 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19`

```console
$ docker pull odoo@sha256:3183c50b5b093d91920bc92bb5213f3cf2292ba3d7d37a53c591bc0f2ec2f260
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
$ docker pull odoo@sha256:9cfd8ed288aff7817743c1ab7099de21b738c8c8a48a4551a6172b1acd622024
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **703.4 MB (703424952 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1b98d54cae0645038adb01250285835c2f59e7fad0d2e13aaf620f847e320bb`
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
# Wed, 02 Dec 2026 05:18:17 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:17 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:17 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:17 GMT
ARG TARGETARCH=amd64
# Wed, 02 Dec 2026 05:18:17 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:22 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:32 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:32 GMT
ENV ODOO_VERSION=19.0
# Wed, 02 Dec 2026 05:19:32 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:32 GMT
ARG ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
# Wed, 02 Dec 2026 05:20:44 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:45 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:45 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:45 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:45 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ee8cf710f4b6eaab4f1667cce7df4de828fcaf4d666988439cd4353edb4590b`  
		Last Modified: Wed, 02 Dec 2026 05:22:40 GMT  
		Size: 241.1 MB (241137643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3f2a424338428bd3a70f2e219de476816c04d3a41952663dda2e06de14946ac`  
		Last Modified: Wed, 02 Dec 2026 05:22:31 GMT  
		Size: 14.2 MB (14228461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:527f9337c01df3a83dc772e6f25d4bdf186293657dae926ce59f2a45f36f02e7`  
		Last Modified: Wed, 02 Dec 2026 05:22:30 GMT  
		Size: 882.1 KB (882087 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e1a4a1222e70f63d3328475d22e414af7c68033a02995dae969390c01baee08`  
		Last Modified: Wed, 02 Dec 2026 05:22:42 GMT  
		Size: 417.4 MB (417380192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21de591239e6166704fa89c1424be761637aac255466a67fdbce1938c3a28930`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d91b3286efab604c1ee760bcd4139142b48db6c1d22fc4973c4b65d85501e47b`  
		Last Modified: Wed, 02 Dec 2026 05:22:32 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:363a627a0c67218f6f4bb00765db9aefb4e879e96d186d233b79b14f91320fb0`  
		Last Modified: Wed, 02 Dec 2026 05:22:33 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22b42dcf707f9a385c0a8f77e2b54a13e31642f2fafb0cc1788a6c5a7ea3daf7`  
		Last Modified: Wed, 02 Dec 2026 05:22:33 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:0f8886245a925875b6634fe16471931bcb3ed5f20b53128be36c0894a8bbb240
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.8 MB (52788531 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c5b2988d4b83689b74503134a5fa5713b20062bc63dd96ab8d1455b865eb39e`

```dockerfile
```

-	Layers:
	-	`sha256:8b051ea1bb40ee6c81448ffba5515b4e99fb1da09fc65d873fd0edce9fa52c21`  
		Last Modified: Wed, 02 Dec 2026 05:22:34 GMT  
		Size: 52.8 MB (52761334 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a16054fad4adadbb27cbf48045b3434756c273160e7d788dd098e609dd147ee`  
		Last Modified: Wed, 02 Dec 2026 05:22:30 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:70359062a5835a5210844099cb5dad70aa26b770c89d404a6bbdfc39cbc7b9f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **699.8 MB (699765539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e3b3a04dfb09a810a7a9968478b8142c09bb6230571953adcfd2a4c42d41efd`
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
# Wed, 02 Dec 2026 05:18:19 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:19 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:19 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:19 GMT
ARG TARGETARCH=arm64
# Wed, 02 Dec 2026 05:18:19 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:26 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:24 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:24 GMT
ENV ODOO_VERSION=19.0
# Wed, 02 Dec 2026 05:19:24 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:24 GMT
ARG ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
# Wed, 02 Dec 2026 05:20:30 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:30 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:30 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:30 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:30 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:30 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b59359e83e53b8eba38766ef7a11264bdf8a91e58e6bed2518234a3fc04fcd7`  
		Last Modified: Wed, 02 Dec 2026 05:22:32 GMT  
		Size: 238.5 MB (238472596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7ce33f6952e4cd88dca1ca56d31cfad2fa13124c623861020eef22a05e8f700`  
		Last Modified: Wed, 02 Dec 2026 05:22:22 GMT  
		Size: 14.2 MB (14206392 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ef8a4c60f142e6eaf910513b39832ed2ea3ac7e6b07f0bb4e212b6034647ed2`  
		Last Modified: Wed, 02 Dec 2026 05:22:21 GMT  
		Size: 882.3 KB (882258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfaf369b034b7578a39bd5350dc65d1f0ca839a66c4218c8131aef247677a15d`  
		Last Modified: Wed, 02 Dec 2026 05:22:35 GMT  
		Size: 417.2 MB (417237168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21de591239e6166704fa89c1424be761637aac255466a67fdbce1938c3a28930`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4ed0ab7dc078010376e97efc9848cb1fa1b6bcf741b8ba34a960730abc4e7c`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75f411bb0b83ab0240a112d0f81d1565e8271195f8b6da393b07e2e91acec59c`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:360f5092aa4de8bb9c30b4b140d56d1c3973d7bd4e658ea85d875b112ebc8e89`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:a42f81e19d29c4066f39a20091ab5dfc98c787acebe83d98518e7d415bcf45c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.8 MB (52795955 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8aec4ecdc4e2f648bac2bc1dd2b9ed3598fe23039db4303febdfe09c5801a12`

```dockerfile
```

-	Layers:
	-	`sha256:d83f84e01c42106b09204a2f63e462e0b9b9b05e2b7a8953d33c649882799bd6`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 52.8 MB (52768606 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8bdca9c39128637f05b9a37db4c4467252a6b43ab7fd9d26c143ec8864b90fc3`  
		Last Modified: Wed, 02 Dec 2026 05:22:21 GMT  
		Size: 27.3 KB (27349 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19` - linux; ppc64le

```console
$ docker pull odoo@sha256:8dbb5fcaa43b8d3b2f751f7c3ad2b1f94c460b1d4c32273f43b9bef59c96a4d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **720.2 MB (720191347 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9955ed43f60667fa271cc1cf9e996192cecec0c9c52103a568c1b101d7f03c1b`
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
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
# Wed, 02 Dec 2026 06:00:32 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 06:00:34 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 06:00:36 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 06:00:37 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 06:00:37 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 06:00:37 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
USER odoo
# Wed, 02 Dec 2026 06:00:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 06:00:37 GMT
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
	-	`sha256:b9a450397c2a4973543afa86dcec2447bb875f8f3fea4817b7776e2126526935`  
		Last Modified: Wed, 02 Dec 2026 06:05:06 GMT  
		Size: 418.0 MB (418049928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac24bcb2d64fa8b70f57fc316322fd8386a7afd821cfac8a15946ebdea28f279`  
		Last Modified: Wed, 02 Dec 2026 06:04:54 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e4fcc3ac752ee3e700c964f9a550bb09d888e20430dba4ca2f5a2dfa4f2f0fd`  
		Last Modified: Wed, 02 Dec 2026 06:04:55 GMT  
		Size: 558.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c0d4091f9ed5a72c36564c960272432f9cb1fc6377aa1d333ccbd988a69d8cd`  
		Last Modified: Wed, 02 Dec 2026 06:04:55 GMT  
		Size: 600.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17c3f77e69aa2be55d30e7be360720448f019f6c8d3201ceb025c160695c0241`  
		Last Modified: Wed, 02 Dec 2026 06:04:56 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19` - unknown; unknown

```console
$ docker pull odoo@sha256:78f40c765f07054c6afbe9c9660df876ce21ed24b9bf8af11c2d7c849af3da36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.8 MB (52796949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c252247fcc8bbe84e082a030b8ce284d7dee5df7883f1bba8e6b94a7fec63171`

```dockerfile
```

-	Layers:
	-	`sha256:d985e08c127ee43d6a6cb7ce6d549ec144f5d382a803a621c455a54248b09e11`  
		Last Modified: Wed, 02 Dec 2026 06:04:56 GMT  
		Size: 52.8 MB (52769698 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e80701ca1aa2195d46679a75a0fc36b6570a0b00cdef8079bc15867e4db49b6`  
		Last Modified: Wed, 02 Dec 2026 06:04:52 GMT  
		Size: 27.3 KB (27251 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19.0`

```console
$ docker pull odoo@sha256:3183c50b5b093d91920bc92bb5213f3cf2292ba3d7d37a53c591bc0f2ec2f260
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
$ docker pull odoo@sha256:9cfd8ed288aff7817743c1ab7099de21b738c8c8a48a4551a6172b1acd622024
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **703.4 MB (703424952 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1b98d54cae0645038adb01250285835c2f59e7fad0d2e13aaf620f847e320bb`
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
# Wed, 02 Dec 2026 05:18:17 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:17 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:17 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:17 GMT
ARG TARGETARCH=amd64
# Wed, 02 Dec 2026 05:18:17 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:22 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:32 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:32 GMT
ENV ODOO_VERSION=19.0
# Wed, 02 Dec 2026 05:19:32 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:32 GMT
ARG ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
# Wed, 02 Dec 2026 05:20:44 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:45 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:45 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:45 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:45 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ee8cf710f4b6eaab4f1667cce7df4de828fcaf4d666988439cd4353edb4590b`  
		Last Modified: Wed, 02 Dec 2026 05:22:40 GMT  
		Size: 241.1 MB (241137643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3f2a424338428bd3a70f2e219de476816c04d3a41952663dda2e06de14946ac`  
		Last Modified: Wed, 02 Dec 2026 05:22:31 GMT  
		Size: 14.2 MB (14228461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:527f9337c01df3a83dc772e6f25d4bdf186293657dae926ce59f2a45f36f02e7`  
		Last Modified: Wed, 02 Dec 2026 05:22:30 GMT  
		Size: 882.1 KB (882087 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e1a4a1222e70f63d3328475d22e414af7c68033a02995dae969390c01baee08`  
		Last Modified: Wed, 02 Dec 2026 05:22:42 GMT  
		Size: 417.4 MB (417380192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21de591239e6166704fa89c1424be761637aac255466a67fdbce1938c3a28930`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d91b3286efab604c1ee760bcd4139142b48db6c1d22fc4973c4b65d85501e47b`  
		Last Modified: Wed, 02 Dec 2026 05:22:32 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:363a627a0c67218f6f4bb00765db9aefb4e879e96d186d233b79b14f91320fb0`  
		Last Modified: Wed, 02 Dec 2026 05:22:33 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22b42dcf707f9a385c0a8f77e2b54a13e31642f2fafb0cc1788a6c5a7ea3daf7`  
		Last Modified: Wed, 02 Dec 2026 05:22:33 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:0f8886245a925875b6634fe16471931bcb3ed5f20b53128be36c0894a8bbb240
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.8 MB (52788531 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c5b2988d4b83689b74503134a5fa5713b20062bc63dd96ab8d1455b865eb39e`

```dockerfile
```

-	Layers:
	-	`sha256:8b051ea1bb40ee6c81448ffba5515b4e99fb1da09fc65d873fd0edce9fa52c21`  
		Last Modified: Wed, 02 Dec 2026 05:22:34 GMT  
		Size: 52.8 MB (52761334 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a16054fad4adadbb27cbf48045b3434756c273160e7d788dd098e609dd147ee`  
		Last Modified: Wed, 02 Dec 2026 05:22:30 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:70359062a5835a5210844099cb5dad70aa26b770c89d404a6bbdfc39cbc7b9f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **699.8 MB (699765539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e3b3a04dfb09a810a7a9968478b8142c09bb6230571953adcfd2a4c42d41efd`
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
# Wed, 02 Dec 2026 05:18:19 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:19 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:19 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:19 GMT
ARG TARGETARCH=arm64
# Wed, 02 Dec 2026 05:18:19 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:26 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:24 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:24 GMT
ENV ODOO_VERSION=19.0
# Wed, 02 Dec 2026 05:19:24 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:24 GMT
ARG ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
# Wed, 02 Dec 2026 05:20:30 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:30 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:30 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:30 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:30 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:30 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b59359e83e53b8eba38766ef7a11264bdf8a91e58e6bed2518234a3fc04fcd7`  
		Last Modified: Wed, 02 Dec 2026 05:22:32 GMT  
		Size: 238.5 MB (238472596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7ce33f6952e4cd88dca1ca56d31cfad2fa13124c623861020eef22a05e8f700`  
		Last Modified: Wed, 02 Dec 2026 05:22:22 GMT  
		Size: 14.2 MB (14206392 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ef8a4c60f142e6eaf910513b39832ed2ea3ac7e6b07f0bb4e212b6034647ed2`  
		Last Modified: Wed, 02 Dec 2026 05:22:21 GMT  
		Size: 882.3 KB (882258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfaf369b034b7578a39bd5350dc65d1f0ca839a66c4218c8131aef247677a15d`  
		Last Modified: Wed, 02 Dec 2026 05:22:35 GMT  
		Size: 417.2 MB (417237168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21de591239e6166704fa89c1424be761637aac255466a67fdbce1938c3a28930`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4ed0ab7dc078010376e97efc9848cb1fa1b6bcf741b8ba34a960730abc4e7c`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75f411bb0b83ab0240a112d0f81d1565e8271195f8b6da393b07e2e91acec59c`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:360f5092aa4de8bb9c30b4b140d56d1c3973d7bd4e658ea85d875b112ebc8e89`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:a42f81e19d29c4066f39a20091ab5dfc98c787acebe83d98518e7d415bcf45c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.8 MB (52795955 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8aec4ecdc4e2f648bac2bc1dd2b9ed3598fe23039db4303febdfe09c5801a12`

```dockerfile
```

-	Layers:
	-	`sha256:d83f84e01c42106b09204a2f63e462e0b9b9b05e2b7a8953d33c649882799bd6`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 52.8 MB (52768606 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8bdca9c39128637f05b9a37db4c4467252a6b43ab7fd9d26c143ec8864b90fc3`  
		Last Modified: Wed, 02 Dec 2026 05:22:21 GMT  
		Size: 27.3 KB (27349 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0` - linux; ppc64le

```console
$ docker pull odoo@sha256:8dbb5fcaa43b8d3b2f751f7c3ad2b1f94c460b1d4c32273f43b9bef59c96a4d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **720.2 MB (720191347 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9955ed43f60667fa271cc1cf9e996192cecec0c9c52103a568c1b101d7f03c1b`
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
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
# Wed, 02 Dec 2026 06:00:32 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 06:00:34 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 06:00:36 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 06:00:37 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 06:00:37 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 06:00:37 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
USER odoo
# Wed, 02 Dec 2026 06:00:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 06:00:37 GMT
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
	-	`sha256:b9a450397c2a4973543afa86dcec2447bb875f8f3fea4817b7776e2126526935`  
		Last Modified: Wed, 02 Dec 2026 06:05:06 GMT  
		Size: 418.0 MB (418049928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac24bcb2d64fa8b70f57fc316322fd8386a7afd821cfac8a15946ebdea28f279`  
		Last Modified: Wed, 02 Dec 2026 06:04:54 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e4fcc3ac752ee3e700c964f9a550bb09d888e20430dba4ca2f5a2dfa4f2f0fd`  
		Last Modified: Wed, 02 Dec 2026 06:04:55 GMT  
		Size: 558.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c0d4091f9ed5a72c36564c960272432f9cb1fc6377aa1d333ccbd988a69d8cd`  
		Last Modified: Wed, 02 Dec 2026 06:04:55 GMT  
		Size: 600.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17c3f77e69aa2be55d30e7be360720448f019f6c8d3201ceb025c160695c0241`  
		Last Modified: Wed, 02 Dec 2026 06:04:56 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0` - unknown; unknown

```console
$ docker pull odoo@sha256:78f40c765f07054c6afbe9c9660df876ce21ed24b9bf8af11c2d7c849af3da36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.8 MB (52796949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c252247fcc8bbe84e082a030b8ce284d7dee5df7883f1bba8e6b94a7fec63171`

```dockerfile
```

-	Layers:
	-	`sha256:d985e08c127ee43d6a6cb7ce6d549ec144f5d382a803a621c455a54248b09e11`  
		Last Modified: Wed, 02 Dec 2026 06:04:56 GMT  
		Size: 52.8 MB (52769698 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e80701ca1aa2195d46679a75a0fc36b6570a0b00cdef8079bc15867e4db49b6`  
		Last Modified: Wed, 02 Dec 2026 06:04:52 GMT  
		Size: 27.3 KB (27251 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:19.0-20261123`

```console
$ docker pull odoo@sha256:3183c50b5b093d91920bc92bb5213f3cf2292ba3d7d37a53c591bc0f2ec2f260
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:19.0-20261123` - linux; amd64

```console
$ docker pull odoo@sha256:9cfd8ed288aff7817743c1ab7099de21b738c8c8a48a4551a6172b1acd622024
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **703.4 MB (703424952 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1b98d54cae0645038adb01250285835c2f59e7fad0d2e13aaf620f847e320bb`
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
# Wed, 02 Dec 2026 05:18:17 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:17 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:17 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:17 GMT
ARG TARGETARCH=amd64
# Wed, 02 Dec 2026 05:18:17 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:22 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:32 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:32 GMT
ENV ODOO_VERSION=19.0
# Wed, 02 Dec 2026 05:19:32 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:32 GMT
ARG ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
# Wed, 02 Dec 2026 05:20:44 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:45 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:45 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:45 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:45 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:45 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ee8cf710f4b6eaab4f1667cce7df4de828fcaf4d666988439cd4353edb4590b`  
		Last Modified: Wed, 02 Dec 2026 05:22:40 GMT  
		Size: 241.1 MB (241137643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3f2a424338428bd3a70f2e219de476816c04d3a41952663dda2e06de14946ac`  
		Last Modified: Wed, 02 Dec 2026 05:22:31 GMT  
		Size: 14.2 MB (14228461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:527f9337c01df3a83dc772e6f25d4bdf186293657dae926ce59f2a45f36f02e7`  
		Last Modified: Wed, 02 Dec 2026 05:22:30 GMT  
		Size: 882.1 KB (882087 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e1a4a1222e70f63d3328475d22e414af7c68033a02995dae969390c01baee08`  
		Last Modified: Wed, 02 Dec 2026 05:22:42 GMT  
		Size: 417.4 MB (417380192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21de591239e6166704fa89c1424be761637aac255466a67fdbce1938c3a28930`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d91b3286efab604c1ee760bcd4139142b48db6c1d22fc4973c4b65d85501e47b`  
		Last Modified: Wed, 02 Dec 2026 05:22:32 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:363a627a0c67218f6f4bb00765db9aefb4e879e96d186d233b79b14f91320fb0`  
		Last Modified: Wed, 02 Dec 2026 05:22:33 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22b42dcf707f9a385c0a8f77e2b54a13e31642f2fafb0cc1788a6c5a7ea3daf7`  
		Last Modified: Wed, 02 Dec 2026 05:22:33 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0-20261123` - unknown; unknown

```console
$ docker pull odoo@sha256:0f8886245a925875b6634fe16471931bcb3ed5f20b53128be36c0894a8bbb240
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.8 MB (52788531 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c5b2988d4b83689b74503134a5fa5713b20062bc63dd96ab8d1455b865eb39e`

```dockerfile
```

-	Layers:
	-	`sha256:8b051ea1bb40ee6c81448ffba5515b4e99fb1da09fc65d873fd0edce9fa52c21`  
		Last Modified: Wed, 02 Dec 2026 05:22:34 GMT  
		Size: 52.8 MB (52761334 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a16054fad4adadbb27cbf48045b3434756c273160e7d788dd098e609dd147ee`  
		Last Modified: Wed, 02 Dec 2026 05:22:30 GMT  
		Size: 27.2 KB (27197 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0-20261123` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:70359062a5835a5210844099cb5dad70aa26b770c89d404a6bbdfc39cbc7b9f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **699.8 MB (699765539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e3b3a04dfb09a810a7a9968478b8142c09bb6230571953adcfd2a4c42d41efd`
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
# Wed, 02 Dec 2026 05:18:19 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:19 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:19 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:19 GMT
ARG TARGETARCH=arm64
# Wed, 02 Dec 2026 05:18:19 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:26 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:24 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:24 GMT
ENV ODOO_VERSION=19.0
# Wed, 02 Dec 2026 05:19:24 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:24 GMT
ARG ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
# Wed, 02 Dec 2026 05:20:30 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:30 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:30 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:30 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:30 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:30 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:30 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b59359e83e53b8eba38766ef7a11264bdf8a91e58e6bed2518234a3fc04fcd7`  
		Last Modified: Wed, 02 Dec 2026 05:22:32 GMT  
		Size: 238.5 MB (238472596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7ce33f6952e4cd88dca1ca56d31cfad2fa13124c623861020eef22a05e8f700`  
		Last Modified: Wed, 02 Dec 2026 05:22:22 GMT  
		Size: 14.2 MB (14206392 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ef8a4c60f142e6eaf910513b39832ed2ea3ac7e6b07f0bb4e212b6034647ed2`  
		Last Modified: Wed, 02 Dec 2026 05:22:21 GMT  
		Size: 882.3 KB (882258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfaf369b034b7578a39bd5350dc65d1f0ca839a66c4218c8131aef247677a15d`  
		Last Modified: Wed, 02 Dec 2026 05:22:35 GMT  
		Size: 417.2 MB (417237168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21de591239e6166704fa89c1424be761637aac255466a67fdbce1938c3a28930`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4ed0ab7dc078010376e97efc9848cb1fa1b6bcf741b8ba34a960730abc4e7c`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 556.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75f411bb0b83ab0240a112d0f81d1565e8271195f8b6da393b07e2e91acec59c`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 596.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:360f5092aa4de8bb9c30b4b140d56d1c3973d7bd4e658ea85d875b112ebc8e89`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0-20261123` - unknown; unknown

```console
$ docker pull odoo@sha256:a42f81e19d29c4066f39a20091ab5dfc98c787acebe83d98518e7d415bcf45c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.8 MB (52795955 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8aec4ecdc4e2f648bac2bc1dd2b9ed3598fe23039db4303febdfe09c5801a12`

```dockerfile
```

-	Layers:
	-	`sha256:d83f84e01c42106b09204a2f63e462e0b9b9b05e2b7a8953d33c649882799bd6`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 52.8 MB (52768606 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8bdca9c39128637f05b9a37db4c4467252a6b43ab7fd9d26c143ec8864b90fc3`  
		Last Modified: Wed, 02 Dec 2026 05:22:21 GMT  
		Size: 27.3 KB (27349 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:19.0-20261123` - linux; ppc64le

```console
$ docker pull odoo@sha256:8dbb5fcaa43b8d3b2f751f7c3ad2b1f94c460b1d4c32273f43b9bef59c96a4d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **720.2 MB (720191347 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9955ed43f60667fa271cc1cf9e996192cecec0c9c52103a568c1b101d7f03c1b`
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
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
# Wed, 02 Dec 2026 06:00:32 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 06:00:34 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 06:00:36 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=a5e98d0287bbfe242e8b34ffd22ca80147e63242
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 06:00:37 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 06:00:37 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 06:00:37 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
USER odoo
# Wed, 02 Dec 2026 06:00:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 06:00:37 GMT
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
	-	`sha256:b9a450397c2a4973543afa86dcec2447bb875f8f3fea4817b7776e2126526935`  
		Last Modified: Wed, 02 Dec 2026 06:05:06 GMT  
		Size: 418.0 MB (418049928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac24bcb2d64fa8b70f57fc316322fd8386a7afd821cfac8a15946ebdea28f279`  
		Last Modified: Wed, 02 Dec 2026 06:04:54 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e4fcc3ac752ee3e700c964f9a550bb09d888e20430dba4ca2f5a2dfa4f2f0fd`  
		Last Modified: Wed, 02 Dec 2026 06:04:55 GMT  
		Size: 558.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c0d4091f9ed5a72c36564c960272432f9cb1fc6377aa1d333ccbd988a69d8cd`  
		Last Modified: Wed, 02 Dec 2026 06:04:55 GMT  
		Size: 600.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17c3f77e69aa2be55d30e7be360720448f019f6c8d3201ceb025c160695c0241`  
		Last Modified: Wed, 02 Dec 2026 06:04:56 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:19.0-20261123` - unknown; unknown

```console
$ docker pull odoo@sha256:78f40c765f07054c6afbe9c9660df876ce21ed24b9bf8af11c2d7c849af3da36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.8 MB (52796949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c252247fcc8bbe84e082a030b8ce284d7dee5df7883f1bba8e6b94a7fec63171`

```dockerfile
```

-	Layers:
	-	`sha256:d985e08c127ee43d6a6cb7ce6d549ec144f5d382a803a621c455a54248b09e11`  
		Last Modified: Wed, 02 Dec 2026 06:04:56 GMT  
		Size: 52.8 MB (52769698 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e80701ca1aa2195d46679a75a0fc36b6570a0b00cdef8079bc15867e4db49b6`  
		Last Modified: Wed, 02 Dec 2026 06:04:52 GMT  
		Size: 27.3 KB (27251 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20`

```console
$ docker pull odoo@sha256:de237d2dcc399adff4ed49efedc85acd3e70aaac0c54ae12345ceb29b63632fe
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
$ docker pull odoo@sha256:15192b2aef3ad848fe170e80720377d031785a092b07899a28165053b4d5f3f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **810.2 MB (810203888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2be01632cc73c86e3b7e2cfc06d13159ef10a73f85ac4e612281a59282bee6b`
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
# Wed, 02 Dec 2026 05:18:17 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:17 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:17 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:17 GMT
ARG TARGETARCH=amd64
# Wed, 02 Dec 2026 05:18:17 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:22 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:29 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:29 GMT
ENV ODOO_VERSION=20.0
# Wed, 02 Dec 2026 05:19:29 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:29 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 05:20:38 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:38 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:38 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:38 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:38 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:632ef364864aeb390a32b20307a68d44792cedb5f1c5d48aa5657be56c3893df`  
		Last Modified: Wed, 02 Dec 2026 05:22:31 GMT  
		Size: 241.1 MB (241138044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4b739df082a56d1f0c70542c55f6561d522c4813d7aac6340fa29ea71fe2575`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 14.2 MB (14228542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223d4aa2ebb8fd1d56ab959ac7929924c199fb8cf3c63fb7543b77338cb8e3c2`  
		Last Modified: Wed, 02 Dec 2026 05:22:22 GMT  
		Size: 882.1 KB (882140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c59efce174c8de40937c056b8f4bbae2442b72a8178da8643711d047e19d73`  
		Last Modified: Wed, 02 Dec 2026 05:22:37 GMT  
		Size: 524.2 MB (524158574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21de591239e6166704fa89c1424be761637aac255466a67fdbce1938c3a28930`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4d661c1af46dd6b8406a6476a15c2e462b89027a239247c6ec0da5028310b82`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14c5f038d3416ea6a4dc637095d9a90c0faf7e33d15206c2ef7ead4db466d6c4`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 605.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdedfe7056e8aa0124b0db447c26998d433bf5c1ba31b755448d0e4423946b09`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:6d108dd385f5450538d0d803911b4eed12f759e082614e72d2424f93889ca4f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55611235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b7b8291301a13dc37ba966886eabea81fa084396e38147564419eeff9d06c1a`

```dockerfile
```

-	Layers:
	-	`sha256:7d54305c0e5476a623d464f5793af26adee2b48ad5e33f39904bece5808eed1a`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 55.6 MB (55583744 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63fcc4cb8ca0f37ff9f862458cd7266034dda25f82715224bd3b912b8e0122e8`  
		Last Modified: Wed, 02 Dec 2026 05:22:22 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:936ef857838666ee4bb647f2caff0cf59d8002291e5a635d2a6f5aa35706d811
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **806.5 MB (806516488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1a1cd1b8990a8130c4f5f960dd1592d02149f541264e7b985410580802ee2b2`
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
# Wed, 02 Dec 2026 05:18:00 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:00 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:00 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:00 GMT
ARG TARGETARCH=arm64
# Wed, 02 Dec 2026 05:18:00 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:07 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:08 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:08 GMT
ENV ODOO_VERSION=20.0
# Wed, 02 Dec 2026 05:19:08 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:08 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 05:20:23 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:24 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:24 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:24 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:24 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ba19eaf9c99d1a990a9afd244c263b9e2f2923e00cf0e505efbc5764b66be20`  
		Last Modified: Wed, 02 Dec 2026 05:22:31 GMT  
		Size: 238.5 MB (238472561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fe9609dafb3f054e5fe8216d162b62143fd72f0d055a98ad5507a30ad216044`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 14.2 MB (14206459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a9880b13570dd06fa237627822e76480db804abf05becf95c1202a82519c905`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 882.2 KB (882157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c614ba7d222a4fb580eb6d42f783f2120acdcb199ac5dd8ed334fb7b70556e8d`  
		Last Modified: Wed, 02 Dec 2026 05:22:36 GMT  
		Size: 524.0 MB (523988166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e815d5f11c4bb8c9ed36220d56c24be6e0dbb4731c277abb70e92f5117ed84da`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cd47cd3bed7e11dba748b280779e146497f267d7f81a0f297ba63f823abb4b6`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e44df69f2b7fdbd52e665bdf784b6a27a2e3a1f9069ae9ac339908d45aa9c72`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 607.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9539dee8d949edac976c7e72ec690a4014336c3366f75b7a39a89a02667bfbb6`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:7309fa7e28040f2668ae69c60055994d34652825fdd1bb019a0e853ce61c841c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55618683 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77fdf57f4efbd11d34d35cb17a32da5ad4055ba54d8c70bc3fa0feed055f7dd7`

```dockerfile
```

-	Layers:
	-	`sha256:9d6ab7291bd9a01edce573cd52d9ff365a849af47572a6d8d305aba725d59ff0`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 55.6 MB (55591028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f99f42629da7d9399d87202b0531756194fe361c6676cb236779489d3a27dbe1`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20` - linux; ppc64le

```console
$ docker pull odoo@sha256:a718590ea3110f061108e6bc71c61e1d20dc16361351c154db02d1f2cd762916
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **827.0 MB (826977204 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6169b6ed9c9e0a56569906b46209370d1db387b5da31e9408fbb5b737ff309e9`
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
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 06:00:34 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 06:00:36 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 06:00:37 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 06:00:37 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 06:00:38 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 06:00:38 GMT
USER odoo
# Wed, 02 Dec 2026 06:00:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 06:00:38 GMT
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
	-	`sha256:4424f297d05de52886292d34d45f8d5465f5a1cbdd5b7d93dd77c8d2d8431ae6`  
		Last Modified: Wed, 02 Dec 2026 06:05:28 GMT  
		Size: 524.8 MB (524835771 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fd1f9d13375a8a4fa30b7df2aedea205b8f339ae441af698d87fdd0c0bf9fbc`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa5fdb7a50bd9f31550bd51dc0333116a4f68f5e673061cff38164fed8cf0205`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fbc0546a41d033f8635551b97528efd0b7d510c780a82c8db82113d7250b549`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f162462053483e475eeccbcc2546d9593931965137689172ac141b1c4c6af869`  
		Last Modified: Wed, 02 Dec 2026 06:05:18 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20` - unknown; unknown

```console
$ docker pull odoo@sha256:e0365c39ad581d6ce46021a6d892a892e39974305a401b9d68240aac99f03e77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55619667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ed1a41190704454ccc7262ba4610129ce917718856f766b2343fa17e858b7bc`

```dockerfile
```

-	Layers:
	-	`sha256:2f055174e61b0562c5bf369c66343b2c5846c48d52ea2c6812e67999482e2f0d`  
		Last Modified: Wed, 02 Dec 2026 06:05:19 GMT  
		Size: 55.6 MB (55592114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:99e040ca1c303e3bfa5fc710eb1fadf40ce3d324c4eb7d6d67119a6dde70011f`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20.0`

```console
$ docker pull odoo@sha256:de237d2dcc399adff4ed49efedc85acd3e70aaac0c54ae12345ceb29b63632fe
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
$ docker pull odoo@sha256:15192b2aef3ad848fe170e80720377d031785a092b07899a28165053b4d5f3f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **810.2 MB (810203888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2be01632cc73c86e3b7e2cfc06d13159ef10a73f85ac4e612281a59282bee6b`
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
# Wed, 02 Dec 2026 05:18:17 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:17 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:17 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:17 GMT
ARG TARGETARCH=amd64
# Wed, 02 Dec 2026 05:18:17 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:22 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:29 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:29 GMT
ENV ODOO_VERSION=20.0
# Wed, 02 Dec 2026 05:19:29 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:29 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 05:20:38 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:38 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:38 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:38 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:38 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:632ef364864aeb390a32b20307a68d44792cedb5f1c5d48aa5657be56c3893df`  
		Last Modified: Wed, 02 Dec 2026 05:22:31 GMT  
		Size: 241.1 MB (241138044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4b739df082a56d1f0c70542c55f6561d522c4813d7aac6340fa29ea71fe2575`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 14.2 MB (14228542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223d4aa2ebb8fd1d56ab959ac7929924c199fb8cf3c63fb7543b77338cb8e3c2`  
		Last Modified: Wed, 02 Dec 2026 05:22:22 GMT  
		Size: 882.1 KB (882140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c59efce174c8de40937c056b8f4bbae2442b72a8178da8643711d047e19d73`  
		Last Modified: Wed, 02 Dec 2026 05:22:37 GMT  
		Size: 524.2 MB (524158574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21de591239e6166704fa89c1424be761637aac255466a67fdbce1938c3a28930`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4d661c1af46dd6b8406a6476a15c2e462b89027a239247c6ec0da5028310b82`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14c5f038d3416ea6a4dc637095d9a90c0faf7e33d15206c2ef7ead4db466d6c4`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 605.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdedfe7056e8aa0124b0db447c26998d433bf5c1ba31b755448d0e4423946b09`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:6d108dd385f5450538d0d803911b4eed12f759e082614e72d2424f93889ca4f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55611235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b7b8291301a13dc37ba966886eabea81fa084396e38147564419eeff9d06c1a`

```dockerfile
```

-	Layers:
	-	`sha256:7d54305c0e5476a623d464f5793af26adee2b48ad5e33f39904bece5808eed1a`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 55.6 MB (55583744 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63fcc4cb8ca0f37ff9f862458cd7266034dda25f82715224bd3b912b8e0122e8`  
		Last Modified: Wed, 02 Dec 2026 05:22:22 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:936ef857838666ee4bb647f2caff0cf59d8002291e5a635d2a6f5aa35706d811
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **806.5 MB (806516488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1a1cd1b8990a8130c4f5f960dd1592d02149f541264e7b985410580802ee2b2`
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
# Wed, 02 Dec 2026 05:18:00 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:00 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:00 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:00 GMT
ARG TARGETARCH=arm64
# Wed, 02 Dec 2026 05:18:00 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:07 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:08 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:08 GMT
ENV ODOO_VERSION=20.0
# Wed, 02 Dec 2026 05:19:08 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:08 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 05:20:23 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:24 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:24 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:24 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:24 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ba19eaf9c99d1a990a9afd244c263b9e2f2923e00cf0e505efbc5764b66be20`  
		Last Modified: Wed, 02 Dec 2026 05:22:31 GMT  
		Size: 238.5 MB (238472561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fe9609dafb3f054e5fe8216d162b62143fd72f0d055a98ad5507a30ad216044`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 14.2 MB (14206459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a9880b13570dd06fa237627822e76480db804abf05becf95c1202a82519c905`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 882.2 KB (882157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c614ba7d222a4fb580eb6d42f783f2120acdcb199ac5dd8ed334fb7b70556e8d`  
		Last Modified: Wed, 02 Dec 2026 05:22:36 GMT  
		Size: 524.0 MB (523988166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e815d5f11c4bb8c9ed36220d56c24be6e0dbb4731c277abb70e92f5117ed84da`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cd47cd3bed7e11dba748b280779e146497f267d7f81a0f297ba63f823abb4b6`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e44df69f2b7fdbd52e665bdf784b6a27a2e3a1f9069ae9ac339908d45aa9c72`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 607.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9539dee8d949edac976c7e72ec690a4014336c3366f75b7a39a89a02667bfbb6`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:7309fa7e28040f2668ae69c60055994d34652825fdd1bb019a0e853ce61c841c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55618683 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77fdf57f4efbd11d34d35cb17a32da5ad4055ba54d8c70bc3fa0feed055f7dd7`

```dockerfile
```

-	Layers:
	-	`sha256:9d6ab7291bd9a01edce573cd52d9ff365a849af47572a6d8d305aba725d59ff0`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 55.6 MB (55591028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f99f42629da7d9399d87202b0531756194fe361c6676cb236779489d3a27dbe1`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0` - linux; ppc64le

```console
$ docker pull odoo@sha256:a718590ea3110f061108e6bc71c61e1d20dc16361351c154db02d1f2cd762916
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **827.0 MB (826977204 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6169b6ed9c9e0a56569906b46209370d1db387b5da31e9408fbb5b737ff309e9`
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
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 06:00:34 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 06:00:36 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 06:00:37 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 06:00:37 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 06:00:38 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 06:00:38 GMT
USER odoo
# Wed, 02 Dec 2026 06:00:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 06:00:38 GMT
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
	-	`sha256:4424f297d05de52886292d34d45f8d5465f5a1cbdd5b7d93dd77c8d2d8431ae6`  
		Last Modified: Wed, 02 Dec 2026 06:05:28 GMT  
		Size: 524.8 MB (524835771 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fd1f9d13375a8a4fa30b7df2aedea205b8f339ae441af698d87fdd0c0bf9fbc`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa5fdb7a50bd9f31550bd51dc0333116a4f68f5e673061cff38164fed8cf0205`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fbc0546a41d033f8635551b97528efd0b7d510c780a82c8db82113d7250b549`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f162462053483e475eeccbcc2546d9593931965137689172ac141b1c4c6af869`  
		Last Modified: Wed, 02 Dec 2026 06:05:18 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0` - unknown; unknown

```console
$ docker pull odoo@sha256:e0365c39ad581d6ce46021a6d892a892e39974305a401b9d68240aac99f03e77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55619667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ed1a41190704454ccc7262ba4610129ce917718856f766b2343fa17e858b7bc`

```dockerfile
```

-	Layers:
	-	`sha256:2f055174e61b0562c5bf369c66343b2c5846c48d52ea2c6812e67999482e2f0d`  
		Last Modified: Wed, 02 Dec 2026 06:05:19 GMT  
		Size: 55.6 MB (55592114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:99e040ca1c303e3bfa5fc710eb1fadf40ce3d324c4eb7d6d67119a6dde70011f`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:20.0-20261123`

```console
$ docker pull odoo@sha256:de237d2dcc399adff4ed49efedc85acd3e70aaac0c54ae12345ceb29b63632fe
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:20.0-20261123` - linux; amd64

```console
$ docker pull odoo@sha256:15192b2aef3ad848fe170e80720377d031785a092b07899a28165053b4d5f3f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **810.2 MB (810203888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2be01632cc73c86e3b7e2cfc06d13159ef10a73f85ac4e612281a59282bee6b`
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
# Wed, 02 Dec 2026 05:18:17 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:17 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:17 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:17 GMT
ARG TARGETARCH=amd64
# Wed, 02 Dec 2026 05:18:17 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:22 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:29 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:29 GMT
ENV ODOO_VERSION=20.0
# Wed, 02 Dec 2026 05:19:29 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:29 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 05:20:38 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:38 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:38 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:38 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:38 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:632ef364864aeb390a32b20307a68d44792cedb5f1c5d48aa5657be56c3893df`  
		Last Modified: Wed, 02 Dec 2026 05:22:31 GMT  
		Size: 241.1 MB (241138044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4b739df082a56d1f0c70542c55f6561d522c4813d7aac6340fa29ea71fe2575`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 14.2 MB (14228542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223d4aa2ebb8fd1d56ab959ac7929924c199fb8cf3c63fb7543b77338cb8e3c2`  
		Last Modified: Wed, 02 Dec 2026 05:22:22 GMT  
		Size: 882.1 KB (882140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c59efce174c8de40937c056b8f4bbae2442b72a8178da8643711d047e19d73`  
		Last Modified: Wed, 02 Dec 2026 05:22:37 GMT  
		Size: 524.2 MB (524158574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21de591239e6166704fa89c1424be761637aac255466a67fdbce1938c3a28930`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4d661c1af46dd6b8406a6476a15c2e462b89027a239247c6ec0da5028310b82`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14c5f038d3416ea6a4dc637095d9a90c0faf7e33d15206c2ef7ead4db466d6c4`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 605.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdedfe7056e8aa0124b0db447c26998d433bf5c1ba31b755448d0e4423946b09`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0-20261123` - unknown; unknown

```console
$ docker pull odoo@sha256:6d108dd385f5450538d0d803911b4eed12f759e082614e72d2424f93889ca4f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55611235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b7b8291301a13dc37ba966886eabea81fa084396e38147564419eeff9d06c1a`

```dockerfile
```

-	Layers:
	-	`sha256:7d54305c0e5476a623d464f5793af26adee2b48ad5e33f39904bece5808eed1a`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 55.6 MB (55583744 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63fcc4cb8ca0f37ff9f862458cd7266034dda25f82715224bd3b912b8e0122e8`  
		Last Modified: Wed, 02 Dec 2026 05:22:22 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0-20261123` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:936ef857838666ee4bb647f2caff0cf59d8002291e5a635d2a6f5aa35706d811
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **806.5 MB (806516488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1a1cd1b8990a8130c4f5f960dd1592d02149f541264e7b985410580802ee2b2`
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
# Wed, 02 Dec 2026 05:18:00 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:00 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:00 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:00 GMT
ARG TARGETARCH=arm64
# Wed, 02 Dec 2026 05:18:00 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:07 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:08 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:08 GMT
ENV ODOO_VERSION=20.0
# Wed, 02 Dec 2026 05:19:08 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:08 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 05:20:23 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:24 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:24 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:24 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:24 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ba19eaf9c99d1a990a9afd244c263b9e2f2923e00cf0e505efbc5764b66be20`  
		Last Modified: Wed, 02 Dec 2026 05:22:31 GMT  
		Size: 238.5 MB (238472561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fe9609dafb3f054e5fe8216d162b62143fd72f0d055a98ad5507a30ad216044`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 14.2 MB (14206459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a9880b13570dd06fa237627822e76480db804abf05becf95c1202a82519c905`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 882.2 KB (882157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c614ba7d222a4fb580eb6d42f783f2120acdcb199ac5dd8ed334fb7b70556e8d`  
		Last Modified: Wed, 02 Dec 2026 05:22:36 GMT  
		Size: 524.0 MB (523988166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e815d5f11c4bb8c9ed36220d56c24be6e0dbb4731c277abb70e92f5117ed84da`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cd47cd3bed7e11dba748b280779e146497f267d7f81a0f297ba63f823abb4b6`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e44df69f2b7fdbd52e665bdf784b6a27a2e3a1f9069ae9ac339908d45aa9c72`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 607.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9539dee8d949edac976c7e72ec690a4014336c3366f75b7a39a89a02667bfbb6`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0-20261123` - unknown; unknown

```console
$ docker pull odoo@sha256:7309fa7e28040f2668ae69c60055994d34652825fdd1bb019a0e853ce61c841c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55618683 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77fdf57f4efbd11d34d35cb17a32da5ad4055ba54d8c70bc3fa0feed055f7dd7`

```dockerfile
```

-	Layers:
	-	`sha256:9d6ab7291bd9a01edce573cd52d9ff365a849af47572a6d8d305aba725d59ff0`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 55.6 MB (55591028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f99f42629da7d9399d87202b0531756194fe361c6676cb236779489d3a27dbe1`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:20.0-20261123` - linux; ppc64le

```console
$ docker pull odoo@sha256:a718590ea3110f061108e6bc71c61e1d20dc16361351c154db02d1f2cd762916
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **827.0 MB (826977204 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6169b6ed9c9e0a56569906b46209370d1db387b5da31e9408fbb5b737ff309e9`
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
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 06:00:34 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 06:00:36 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 06:00:37 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 06:00:37 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 06:00:38 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 06:00:38 GMT
USER odoo
# Wed, 02 Dec 2026 06:00:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 06:00:38 GMT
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
	-	`sha256:4424f297d05de52886292d34d45f8d5465f5a1cbdd5b7d93dd77c8d2d8431ae6`  
		Last Modified: Wed, 02 Dec 2026 06:05:28 GMT  
		Size: 524.8 MB (524835771 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fd1f9d13375a8a4fa30b7df2aedea205b8f339ae441af698d87fdd0c0bf9fbc`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa5fdb7a50bd9f31550bd51dc0333116a4f68f5e673061cff38164fed8cf0205`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fbc0546a41d033f8635551b97528efd0b7d510c780a82c8db82113d7250b549`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f162462053483e475eeccbcc2546d9593931965137689172ac141b1c4c6af869`  
		Last Modified: Wed, 02 Dec 2026 06:05:18 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:20.0-20261123` - unknown; unknown

```console
$ docker pull odoo@sha256:e0365c39ad581d6ce46021a6d892a892e39974305a401b9d68240aac99f03e77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55619667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ed1a41190704454ccc7262ba4610129ce917718856f766b2343fa17e858b7bc`

```dockerfile
```

-	Layers:
	-	`sha256:2f055174e61b0562c5bf369c66343b2c5846c48d52ea2c6812e67999482e2f0d`  
		Last Modified: Wed, 02 Dec 2026 06:05:19 GMT  
		Size: 55.6 MB (55592114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:99e040ca1c303e3bfa5fc710eb1fadf40ce3d324c4eb7d6d67119a6dde70011f`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json

## `odoo:latest`

```console
$ docker pull odoo@sha256:de237d2dcc399adff4ed49efedc85acd3e70aaac0c54ae12345ceb29b63632fe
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
$ docker pull odoo@sha256:15192b2aef3ad848fe170e80720377d031785a092b07899a28165053b4d5f3f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **810.2 MB (810203888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2be01632cc73c86e3b7e2cfc06d13159ef10a73f85ac4e612281a59282bee6b`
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
# Wed, 02 Dec 2026 05:18:17 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:17 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:17 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:17 GMT
ARG TARGETARCH=amd64
# Wed, 02 Dec 2026 05:18:17 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:22 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:29 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:29 GMT
ENV ODOO_VERSION=20.0
# Wed, 02 Dec 2026 05:19:29 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:29 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 05:20:38 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:38 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:38 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:38 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:38 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:632ef364864aeb390a32b20307a68d44792cedb5f1c5d48aa5657be56c3893df`  
		Last Modified: Wed, 02 Dec 2026 05:22:31 GMT  
		Size: 241.1 MB (241138044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4b739df082a56d1f0c70542c55f6561d522c4813d7aac6340fa29ea71fe2575`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 14.2 MB (14228542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223d4aa2ebb8fd1d56ab959ac7929924c199fb8cf3c63fb7543b77338cb8e3c2`  
		Last Modified: Wed, 02 Dec 2026 05:22:22 GMT  
		Size: 882.1 KB (882140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c59efce174c8de40937c056b8f4bbae2442b72a8178da8643711d047e19d73`  
		Last Modified: Wed, 02 Dec 2026 05:22:37 GMT  
		Size: 524.2 MB (524158574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21de591239e6166704fa89c1424be761637aac255466a67fdbce1938c3a28930`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4d661c1af46dd6b8406a6476a15c2e462b89027a239247c6ec0da5028310b82`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14c5f038d3416ea6a4dc637095d9a90c0faf7e33d15206c2ef7ead4db466d6c4`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 605.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdedfe7056e8aa0124b0db447c26998d433bf5c1ba31b755448d0e4423946b09`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:6d108dd385f5450538d0d803911b4eed12f759e082614e72d2424f93889ca4f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55611235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b7b8291301a13dc37ba966886eabea81fa084396e38147564419eeff9d06c1a`

```dockerfile
```

-	Layers:
	-	`sha256:7d54305c0e5476a623d464f5793af26adee2b48ad5e33f39904bece5808eed1a`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 55.6 MB (55583744 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63fcc4cb8ca0f37ff9f862458cd7266034dda25f82715224bd3b912b8e0122e8`  
		Last Modified: Wed, 02 Dec 2026 05:22:22 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:latest` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:936ef857838666ee4bb647f2caff0cf59d8002291e5a635d2a6f5aa35706d811
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **806.5 MB (806516488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1a1cd1b8990a8130c4f5f960dd1592d02149f541264e7b985410580802ee2b2`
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
# Wed, 02 Dec 2026 05:18:00 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:00 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:00 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:00 GMT
ARG TARGETARCH=arm64
# Wed, 02 Dec 2026 05:18:00 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:07 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:08 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:08 GMT
ENV ODOO_VERSION=20.0
# Wed, 02 Dec 2026 05:19:08 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:08 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 05:20:23 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:24 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:24 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:24 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:24 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ba19eaf9c99d1a990a9afd244c263b9e2f2923e00cf0e505efbc5764b66be20`  
		Last Modified: Wed, 02 Dec 2026 05:22:31 GMT  
		Size: 238.5 MB (238472561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fe9609dafb3f054e5fe8216d162b62143fd72f0d055a98ad5507a30ad216044`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 14.2 MB (14206459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a9880b13570dd06fa237627822e76480db804abf05becf95c1202a82519c905`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 882.2 KB (882157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c614ba7d222a4fb580eb6d42f783f2120acdcb199ac5dd8ed334fb7b70556e8d`  
		Last Modified: Wed, 02 Dec 2026 05:22:36 GMT  
		Size: 524.0 MB (523988166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e815d5f11c4bb8c9ed36220d56c24be6e0dbb4731c277abb70e92f5117ed84da`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cd47cd3bed7e11dba748b280779e146497f267d7f81a0f297ba63f823abb4b6`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e44df69f2b7fdbd52e665bdf784b6a27a2e3a1f9069ae9ac339908d45aa9c72`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 607.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9539dee8d949edac976c7e72ec690a4014336c3366f75b7a39a89a02667bfbb6`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:7309fa7e28040f2668ae69c60055994d34652825fdd1bb019a0e853ce61c841c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55618683 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77fdf57f4efbd11d34d35cb17a32da5ad4055ba54d8c70bc3fa0feed055f7dd7`

```dockerfile
```

-	Layers:
	-	`sha256:9d6ab7291bd9a01edce573cd52d9ff365a849af47572a6d8d305aba725d59ff0`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 55.6 MB (55591028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f99f42629da7d9399d87202b0531756194fe361c6676cb236779489d3a27dbe1`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:latest` - linux; ppc64le

```console
$ docker pull odoo@sha256:a718590ea3110f061108e6bc71c61e1d20dc16361351c154db02d1f2cd762916
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **827.0 MB (826977204 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6169b6ed9c9e0a56569906b46209370d1db387b5da31e9408fbb5b737ff309e9`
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
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 06:00:34 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 06:00:36 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 06:00:37 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 06:00:37 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 06:00:38 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 06:00:38 GMT
USER odoo
# Wed, 02 Dec 2026 06:00:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 06:00:38 GMT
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
	-	`sha256:4424f297d05de52886292d34d45f8d5465f5a1cbdd5b7d93dd77c8d2d8431ae6`  
		Last Modified: Wed, 02 Dec 2026 06:05:28 GMT  
		Size: 524.8 MB (524835771 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fd1f9d13375a8a4fa30b7df2aedea205b8f339ae441af698d87fdd0c0bf9fbc`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa5fdb7a50bd9f31550bd51dc0333116a4f68f5e673061cff38164fed8cf0205`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fbc0546a41d033f8635551b97528efd0b7d510c780a82c8db82113d7250b549`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f162462053483e475eeccbcc2546d9593931965137689172ac141b1c4c6af869`  
		Last Modified: Wed, 02 Dec 2026 06:05:18 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:e0365c39ad581d6ce46021a6d892a892e39974305a401b9d68240aac99f03e77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55619667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ed1a41190704454ccc7262ba4610129ce917718856f766b2343fa17e858b7bc`

```dockerfile
```

-	Layers:
	-	`sha256:2f055174e61b0562c5bf369c66343b2c5846c48d52ea2c6812e67999482e2f0d`  
		Last Modified: Wed, 02 Dec 2026 06:05:19 GMT  
		Size: 55.6 MB (55592114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:99e040ca1c303e3bfa5fc710eb1fadf40ce3d324c4eb7d6d67119a6dde70011f`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json
