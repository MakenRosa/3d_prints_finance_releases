# 3D Prints Finance — Releases

Este repositório hospeda **apenas os artefatos de distribuição** do aplicativo
desktop **3D Prints Finance**:

- Instaladores do Windows (`.exe`, NSIS)
- O manifesto `latest.yml` usado pelo auto-update (`electron-updater`)

## O que NÃO está aqui

- **Código-fonte** — permanece em repositório privado.
- **Credenciais** — os instaladores não embutem chaves do Firebase nem do OpenAI;
  o acesso a dados depende de uma chave de conta de serviço provisionada
  separadamente em cada máquina.

## Como funciona o auto-update

O app instalado consulta o `latest.yml` da release mais recente, compara a versão
e, havendo uma mais nova, baixa o instalador (validado por hash SHA-512) e oferece
ao usuário um botão para atualizar e reiniciar.

> Releases em rascunho (*draft*) não são vistas pelo auto-update — cada versão
> precisa ser **publicada** para chegar aos usuários.
