# Aether Linux edition of Tiny Container

Fork of [Cateners/tiny_container](https://github.com/Cateners/tiny_container) (GPL-3.0).
Changes: applicationId `cdn.aether.tiny`, app name "Aether Linux", Aether icon,
bundled Aether arm64 proot rootfs (`app/src/main/assets/rootfs.tar.zst`, with `.tiny.yaml`
booting `/usr/bin/aether-proot`, which serves Aurora Desktop over VNC on the Tiny VNC socket).
Build with GitHub Actions (`aether-apk.yml`) or `./gradlew assembleDebug`.
