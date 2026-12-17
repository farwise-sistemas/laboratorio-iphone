# Laboratório de iPhone do FarWise

Os testes de iPhone dos apps do **FarWise** (FarWise OS, Agenda, Cobranças e Loja): o
Simulador de iPhone num Mac do GitHub abre o app no Safari, passa pelas telas e guarda as
fotos. Os fluxos de teste são os da pasta `testes-celular/` do repositório do FarWise,
copiados para cá.

## O que fica público

Este repositório é **público**: tudo o que um teste devolve (foto, registro, endereço) fica
público. Por isso ele só serve a app **sem login, sem segredo e sem chave no endereço**, e o
roteiro só aceita os endereços públicos dos apps do FarWise. Nada de outro sistema roda aqui.

## Como rodar (quem roda é o Claude)

    gh workflow run iphone.yml -R farwise-sistemas/laboratorio-iphone --ref main \
      -f endereco=https://os.farwise.com.br -f pasta=testes-celular

O resultado fica no artefato `teste-em-celular-iphone` da execução, por 7 dias.

## Como mudar

A `main` é protegida: mudança entra por branch e pull request. Fluxo novo nasce no
repositório do FarWise (`testes-celular/`) e é copiado para cá.
