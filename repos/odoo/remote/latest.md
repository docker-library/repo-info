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
