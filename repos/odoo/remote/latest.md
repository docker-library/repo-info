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
