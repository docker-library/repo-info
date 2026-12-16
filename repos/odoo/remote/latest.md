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
