## `mysql:innovation-oraclelinux9`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:innovation-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:innovation-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json
