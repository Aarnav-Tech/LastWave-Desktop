
name: AUR Package Test

on:
  push:
    branches:
      - aur-package-testing
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    container:
      image: archlinux:latest

    steps:
      - name: Install system dependencies
        run: |
          pacman -Syu --noconfirm
          pacman -S --noconfirm \
            base-devel \
            git \
            namcap \
            webkit2gtk-4.1 \
            mpv \
            libappindicator-gtk3

      - name: Checkout
        uses: actions/checkout@v4

      - name: Create build user
        run: |
          useradd -m builder
          chown -R builder:builder "$GITHUB_WORKSPACE"

      - name: Build package
        run: |
          su builder -c \
            "cd '$GITHUB_WORKSPACE' && makepkg -sf --nodeps --noconfirm"

      - name: Inspect package
        run: |
          namcap PKGBUILD
          namcap ./*.pkg.tar.zst
