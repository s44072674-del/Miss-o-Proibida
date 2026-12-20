[app]

# Nome que vai aparecer embaixo do ícone no celular
title = Meu Aplicativo

# Nome interno do pacote (tudo minúsculo, sem espaços ou acentos)
package.name = meuaplicativo
package.domain = org.meuapp

source.dir = .
source.include_exts = py,png,jpg,kv,atlas,wav,mp3,ttf

version = 0.1

# Mude para python3,pygame se o seu projeto usar Pygame
requirements = python3,kivy

# Caminho da sua logo
icon.filename = %(source.dir)s/icone.png

# Orientação da tela: portrait (em pé) ou landscape (deitado)
orientation = portrait
fullscreen = 0

android.permissions = INTERNET
android.accept_sdk_license = True

[buildozer]
log_level = 2
warn_on_root = 1
name: Build APK

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    stesp:
      - name: Baixar arquivos do repositório
        uses: actions/checkout@v4

      - name: Configurar Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.10'

      - name: Instalar dependências do Buildozer
        run: |
          sudo apt-get update
          sudo apt-get install -y git zip unzip openjdk-17-jdk autoconf libtool pkg-config zlib1g-dev libncurses5-dev libncursesw5-dev libtinfo5 cmake libffi-dev libssl-dev libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev libsdl2-ttf-dev libportmidi-dev libswscale-dev libavformat-dev libavcodec-dev
          pip install --upgrade buildozer cython==0.29.36

      - name: Compilar APK com Buildozer
        run: |
          yes | buildozer -v android debug

      - name: Disponibilizar APK para download
        uses: actions/upload-artifact@v4
        with:
          name: meu-aplicativo-apk
          path: bin/*.apk
