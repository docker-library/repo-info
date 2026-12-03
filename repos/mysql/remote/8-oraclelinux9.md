## `mysql:8-oraclelinux9`

```console
$ docker pull mysql@sha256:dda33f32f0a2dce4cdbf3ffc3ea4db2a99d8f3fa4f22ad41986995f5b9fa46e5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:8ab06871f85315a16804c7d32308089e969b40760267cac32ba7f7c5e62de090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230999442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33f341bb4280a492e81e481adfb539cfaf0f47e3874bdf8f28f3fcb8fc13fd9a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:33 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:33 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:22 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:13:06 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:06 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:06 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f4cd334839168035b94b5c242419787f7d7393930a85f42d9a6dca76f96cb`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e57b60ea820e8febf5bdd1ab7c12caf45a4d52389b55e7ec4f96cbcaac1574f`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e050b1ee41fcd24c48aa86d6e1ff99d58e3f2184d803194172f027d7311226d`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 6.2 MB (6182710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d41bddfbdc130a7e5b38ccc58eb5941b2015e93123436c0c126c8fa66c939358`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64179b79964540b226737cb392f5dd1782008df8b6e492d25e6f3f1118c3d5a8`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692f38af7bd8986b1a032be83ccb618fcc828014ddb0631a1be16ec2a39405a9`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 51.7 MB (51665441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0577a37eb131a67a5bd1e4c42580d2f6450277121fde5e936b7d1b5ec71e5b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe59ac5e8217d80e2a6948c75f5e6e7c8938c8dfa6f89f432af9402fedc0b4f`  
		Last Modified: Wed, 02 Dec 2026 20:13:40 GMT  
		Size: 132.4 MB (132404947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a598460c4ec01eeff2464b9cac25990a5e3474c8b27af8f0913b405bf475b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:d5d6bcca0a6c4954ecf5377fb247c961cbfe9874f0f47a41c46299c50ddc8149
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53c46368ed6c7725b3c0a2ac9d715be3fa29d61539f96e85c89a9cb8f26847c4`

```dockerfile
```

-	Layers:
	-	`sha256:672814e5dbc5ddbe7c5cbecb53c3271901474601fd1b92b72d0333c27969f5e0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 15.7 MB (15694349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1c12f3f1b94e9c15e46571d54adf5066dfb74666ff03a30cd64bc856e926dcf`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:cba6b7d9c5435f4239230d8ae216ccffd03a2ed79b5f6e5057af47be863fd4dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225662784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e5e8528c51230936f70d9470c51949a96c4d921614fe4231dea8a3527ca75b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:01 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:03 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:03 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:11:42 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:42 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:43 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:43 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1950992dec6b135be277119b5999e1b56aec3306679e514b719903b913a633`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ea1820af02490ca847c775c4f7973f081610d6c776987bcf0902f2af24af39d`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 737.5 KB (737524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8351005aea633a2a777375b5a3a9930d2506497c0db5ba0d8dc32562b4b156f6`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 5.8 MB (5801013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d79a9756a1cf9ec35b535dce009532d30970db7d82515b203659dd6c86a0a54`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954231ca7843212326bafd29bae75e66903a37af1e0a110758c57ee668fc660b`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa13d84bb63c4fcf1c8e7c9edeaa68a14383c80cd93309da0bb7c57c068895e`  
		Last Modified: Wed, 02 Dec 2026 20:12:17 GMT  
		Size: 49.9 MB (49853204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180b115f1a4b67fa8d43d6c0b978b050bc888c5cd5502ac3283fa81e33a89205`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9953bb3a92f3dd5b1eb301e660fb9a9b1ff61b7d5fdae54bf36379540a136bb`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 130.8 MB (130769072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaf3a941dbdd0f1976d1eefd534182e1b445b4741543fac155faca2ab7f8c96`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:9fc41b31a42cb21d590b8a15d2decd5dab5b2cde05b645da7df021683649026b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4bfdfb88d6583daeae28bee13b1fbe9b0a6bfc98545329502433f96a9aef76b`

```dockerfile
```

-	Layers:
	-	`sha256:ea614ebbaa2a6d45ec1623d0f17ad1a2e33df5dcd6edf6824b5dfa951a565be1`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 15.7 MB (15692785 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:031c3a4185615ea718ca70b1d48ed5ba20ecdb26074cf11183de7000a5b28198`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 34.6 KB (34565 bytes)  
		MIME: application/vnd.in-toto+json
