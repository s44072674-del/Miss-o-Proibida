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
